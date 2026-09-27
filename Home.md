# Takt documentation

Takt is **lightweight, privacy-first** web analytics: a script under one kilobyte, zero cookies, zero personal data. You paste one line into the `<head>` and measure your pages and events from your dashboard.

- **≤ 1 kB gzip** — A single file, zero dependencies. Loaded with `defer`, it never blocks rendering.
- **Cookie-free** — No persistent identifier, no fingerprinting. Nothing to ask for in a consent banner.
- **SPA-ready** — The initial pageview is automatic and client-side navigation (History API) is tracked with no config.
- **Do Not Track** — Respects DNT, per-visitor opt-out, and excludes localhost / private IPs by default.

## Where to start

- **[The snippet](The-Snippet)** — The line to paste and your first event, in two minutes.
- **[Installation](Installation)** — CDN, npm or queue: pick your integration method.
- **[Configuration](Configuration)** — Every `data-*` option of the snippet and of `init()`.
- **[Events & payload](Events-and-Payload)** — The exact format posted to ingestion, key by key.
- **[Server-side (Node)](Server-Side-Node)**: `@vskstudio/takt-core/server`, pageviews and events sent from your backend.

> Takt is not open source on the server side, but the integration snippet documented here is public: you can audit it line by line before embedding it.

---
Source: [github.com/taktlytics/takt-core](https://github.com/taktlytics/takt-core) · npm [`@vskstudio/takt-core`](https://www.npmjs.com/package/@vskstudio/takt-core)
