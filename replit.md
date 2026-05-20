# Exatos Consignado

Painel de vendas e gestão de leads para equipe de crédito consignado.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 5000)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React + Vite, TailwindCSS, Recharts, React Query
- API: Express 5
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)

## Where things live

- `lib/api-spec/openapi.yaml` — API contract source of truth
- `lib/db/src/schema/leads.ts` — Leads table schema
- `artifacts/api-server/src/routes/leads.ts` — Leads CRUD + follow-up routes
- `artifacts/api-server/src/routes/dashboard.ts` — Dashboard summary route
- `artifacts/exatos-consignado/src/pages/` — Dashboard, Leads, Configurações pages
- `artifacts/exatos-consignado/src/components/ui/status-badge.tsx` — Color-coded status badge

## Architecture decisions

- OpenAPI-first: all contracts defined in `lib/api-spec/openapi.yaml`, codegen produces React Query hooks and Zod schemas
- AI follow-up messages are generated server-side with template strings keyed by lead ID
- `numeric` Drizzle type for `simulatedValue` (precision 14,2); converted to `Number` in API responses
- Dashboard summary computed from DB on every request (no materialized view needed at this scale)

## Product

Sales management dashboard for a consignment credit ("crédito consignado") team. Features:
- KPI summary cards: closed contracts value, monthly goal %, simulations, pending follow-ups
- Bar charts: leads by status and by supervisor
- Full leads management: add, edit, delete, filter, search
- AI follow-up message generation per lead (WhatsApp-ready text)

## User preferences

_Populate as you build — explicit user instructions worth remembering across sessions._

## Gotchas

- `simulatedValue` is stored as PostgreSQL `numeric` string; always convert with `Number()` before returning in API responses
- Import types from `@workspace/api-client-react` (barrel), not deep paths like `/src/generated/api.schemas`

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
