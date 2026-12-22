# cheapskate

A household investment tracker: a Vue 3 and Vite app on Supabase. This is Tom Clancy's fork of [pickledish/cheapskate](https://github.com/pickledish/cheapskate).

## Commands

```bash
cd frontend
npm ci
npm run lint
npm run format
npm run build
```

Running it needs Docker and the Supabase CLI: `supabase start`, then `npm run dev:local`. `DEVELOPMENT.md` has the full setup.

## Where things are

- `frontend/` is the app. `supabase/migrations/` holds the schema and access rules, and `supabase/functions/` the edge functions.
- `mcp/` is a command line and MCP server for assistants. See `mcp/README.md`.

## Rules

- Work on a branch and open a pull request. Do not push to `main`.
- This file and `CLAUDE.md` belong to the fork. Cut a branch meant for upstream from upstream's `main`, so they stay out of it.
- Do not open issues or pull requests on the upstream repo unless asked.
- Data is shared by family. Every new table needs row-level security that keeps families apart.
- Portfolio history is a stream of updates. Add an update; do not rewrite old ones.
- Never use real account data in tests, seeds or screenshots.
