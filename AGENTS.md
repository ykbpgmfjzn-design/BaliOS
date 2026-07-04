# AGENTS.md

## Cursor Cloud specific instructions

BaliOS is a single-product, 100% client-side app: **Vite + React 19 + TypeScript SPA** (`index.tsx` holds nearly all logic). There is no backend, database, or container. The only local service is the Vite dev server.

- **Run the app (dev):** `npm run dev` — Vite serves on port `3000`, host `0.0.0.0`.
- **Non-obvious URL:** `vite.config.ts` sets `base: '/BaliOS/'`, so the app is served at `http://localhost:3000/BaliOS/`, NOT `http://localhost:3000/`. The bare root path 404s.
- **Type-check / build:** there is no `lint` script. Use `npx tsc --noEmit` for type-checking and `npm run build` (Vite build to `dist/`) to validate a production bundle.
- **Gemini API key:** all AI features (portal HTML generation, Island Guide chatbot, TTS) call Google Gemini directly from the browser. The key is injected at build/dev time from `GEMINI_API_KEY` (read via `vite.config.ts` from `.env.local`) into `process.env.API_KEY`. Without a valid key the UI still loads and responds to interaction (sessions, section rendering, chat drawer), but AI content generation fails silently (errors only in the browser console). To exercise AI features end-to-end, create `.env.local` with `GEMINI_API_KEY=<key>` and restart the dev server.
- **No lockfile** is committed, so `npm install` resolves the latest semver-matching versions.
