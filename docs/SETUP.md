# Setup and deployment

## 1. Google Air Quality API key

1. In Google Cloud Console create or choose a project and enable **Air Quality API**.
2. Create an API key. Restrict it to the _Air Quality API_ only. Because the key is used from your server, add an IP
   address restriction for your server's egress IPs where your host provides stable ones.
3. Put it in `GOOGLE_AIR_QUALITY_API_KEY`. It is sent only from the server (`POST https://airquality.googleapis.com/v1/...`).
   Billing must be enabled on the project; check current pricing and quotas in the Cloud Console.

## 2. Assistant model (Ollama Cloud, Gemma 4)

Create an API key in your Ollama account settings and set `OLLAMA_API_KEY`. The server calls `https://ollama.com/api/chat`
with `Authorization: Bearer <key>`. `OLLAMA_MODEL` defaults to `gemma4:31b`; use any cloud model tag your account can run.
Cloud models do not support structured outputs, so the JSON contract comes from the prompt and every reply is still
validated with Zod and the safety policy before it is shown.

Anthropic is still supported: set `ANTHROPIC_API_KEY` (and `AI_MODEL`). If both keys exist, Ollama is used unless
`AI_PROVIDER=anthropic`.

## 3. Database (Supabase recommended; Neon works)

- Supabase: Project Settings → Database → connection string. Use the **direct** or **session pooler** string for
  migrations. The app disables prepared statements, so the transaction pooler also works at runtime.
- Run `npm run db:migrate`. Migration `0001_enable_rls.sql` turns on Row Level Security on every table and revokes
  `anon`/`authenticated` access if those roles exist. The Node server connects as the table owner and enforces
  authorization in code (owner-scoped SQL, tested). Never expose these tables through Supabase's public REST/Realtime APIs.
- Set `RUN_MIGRATIONS_ON_START=true` only if you want the server to migrate at boot.

## 4. Environment variables

Names only; see `.env.example` for defaults. Secrets must be set in your host's secret store, never committed.

| Variable                                                                                                                                                                                      | Notes                                                                                               |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `NODE_ENV`, `PORT`, `APP_ORIGIN`                                                                                                                                                              | `APP_ORIGIN` must be `https://…` in production; it is also the CSRF/CORS origin                     |
| `DATABASE_URL`, `SESSION_SECRET`                                                                                                                                                              | Required in production; `SESSION_SECRET` 32+ chars (`openssl rand -base64 48`)                      |
| `GOOGLE_AIR_QUALITY_API_KEY`, `OLLAMA_API_KEY` (or `ANTHROPIC_API_KEY`)                                                                                                                       | Required in production (one assistant key is enough)                                                |
| `OLLAMA_MODEL` (gemma4:31b), `OLLAMA_BASE_URL`, `AI_PROVIDER`, `AI_MODEL` (Anthropic only), `AIR_QUALITY_CACHE_TTL_SECONDS` (900), `AIR_QUALITY_STALE_MAX_SECONDS`, `MAX_FORECAST_HOURS` (96) | Tuning                                                                                              |
| `CORS_ALLOWED_ORIGINS`, `FRAME_ANCESTORS`                                                                                                                                                     | Comma separated. `FRAME_ANCESTORS` lists hosts allowed to embed a preview; default is `'self'` only |
| `TRUST_PROXY`                                                                                                                                                                                 | Set `true` behind a reverse proxy so rate limits use the real client IP                             |
| `LIVE_AI_ENABLED`, `GOOGLE_GEMINI_API_KEY`, `GOOGLE_GEMINI_LIVE_MODEL`                                                                                                                        | Optional multimodal module                                                                          |
| `GOOGLE_GEMINI_CHAT_MODEL`                                                                                                                                                                    | Plant chat model (default in `render.yaml`: `gemini-3.5-flash-lite`)                                |
| `LOG_LEVEL`                                                                                                                                                                                   | `info` by default; `debug` locally, `silent` in tests                                               |
| `GOOGLE_AIR_QUALITY_BASE_URL`                                                                                                                                                                 | Tests only; production refuses any host but `airquality.googleapis.com`                             |
| `MAX_LIVE_SESSION_SECONDS`, `LIVE_IDLE_TIMEOUT_SECONDS`                                                                                                                                       | Limits                                                                                              |

## 5. Deploying

Any Node host works (Render, Fly.io, Railway, a VM). Build command `npm ci --include=dev && npm run build` (devDependencies are needed for `tsc` even when `NODE_ENV=production`); start command
`npm start`. Terminate TLS in front of the app and set `APP_ORIGIN` to the https URL; HSTS, `Secure` cookies and
`upgrade-insecure-requests` switch on automatically in production. WebSockets (live voice) must be enabled on the
platform.

## Google sign-in (optional)

1. Google Cloud Console → APIs & Services → Credentials → Create credentials → OAuth client ID → **Web application**.
2. Authorized redirect URI: `<APP_ORIGIN>/api/v1/auth/google/callback` (for local use `http://localhost:3000/api/v1/auth/google/callback`).
3. Configure the OAuth consent screen (scopes `openid`, `email`, `profile`; add test users while the app is in Testing mode).
4. Set `GOOGLE_OAUTH_CLIENT_ID` and `GOOGLE_OAUTH_CLIENT_SECRET` (both or neither). The "Continue with Google" button appears automatically.

Flow: authorization code with PKCE (S256), a signed single-use state cookie, nonce, and server-side code exchange. The same verified email links to the existing account; a first-time user keeps anything already saved in the browser.

## Voice talk (Gemini Live)

Set `GOOGLE_GEMINI_API_KEY` (create it in Google AI Studio), `LIVE_AI_ENABLED=true` and `GOOGLE_GEMINI_LIVE_MODEL` (Render blueprint default: `gemini-3.8-live`; check Google's Live API docs for the current id). The browser needs microphone permission and https. If any of these is missing the Ask & talk page says voice is off and typing keeps working.

## Plant guide and Gemini chat

The Plants page lists nine easy-care houseplants with original illustrations, filtered by room light and pets. The chat uses Gemini text (`GOOGLE_GEMINI_API_KEY` plus `GOOGLE_GEMINI_CHAT_MODEL`, Render default `gemini-3.5-flash-lite`). Replies are schema-validated and blocked if they claim plants clean air, quote an AQI number or include a link. A pet or child eating a plant gets fixed urgent guidance (vet or poison control) without calling the model. If Gemini fails or has not answered within 12 seconds, the assistant model (Gemma 4) answers instead, and the log records `plant chat falling back to assistant model` with a content-free reason.
