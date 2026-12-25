# CryptoPulse-Production

Authoritative private repository preserving the exact deployed Cloudflare Worker backend bundle for **CryptoPulse** (`crypto-pulse-backend`).

## Production release v582

Worker `crypto-pulse-backend` received 100% of traffic at 2026-12-25T12:19:15.886906Z.

- Version `9d40451c-6101-4588-ab75-d42d30eaf697`
- Deployment `f20b2cc0-fa14-40ac-8a88-851b90df2bf4`
- Git refs `production/v582` and `cloudflare-v582`
- Approved implementation `f84c7d404d3ea77cfa35f18e4d096b1ce75d2f23`
- Bundle size 2,464,987 bytes
- SHA-256 `17774c20428db8b2df8dab45bd4be3e97bf5b75e8dedf17bb36cb4c8067dadbb`
- [Deployment verification](metadata/deployment-v582.json) and [bundle integrity](metadata/integrity.json)

## Rollback reference v581

| Field | Value |
| --- | --- |
| Worker Script | `crypto-pulse-backend` |
| Cloudflare Version Number | `581` |
| Cloudflare Version ID | `6ef2ca0b-e3ca-4924-a8d6-33218b2f937b` |
| Cloudflare Deployment ID | `cf91afe6-d504-4fab-ba66-51ff572ca7d8` |
| Traffic Percentage | `100%` (strategy: `percentage`) |
| Worker Tag Annotation | `v577-ui-analysis` |
| Version Created (UTC) | `2026-12-25T07:10:02.755255Z` |
| Deployment Created (UTC) | `2026-12-25T07:11:36.578316Z` |
| Bundle File | `backend/index.js` (`application/javascript+module`) |
| Bundle Size | `2,453,063` bytes |
| Bundle SHA-256 | `b410b314a8034a8cbe8a345bc7abcd82bc5c73c41332b8d55c9f2859098e3327` |
| Cloudflare Script ETag | `bc7802fdcb96e610dd12f10af72b7ab791ff9b8496b510618879b672d032562f` |

## Branch & Tag Structure

- **`production/v581`** — Immutable production baseline branch matching Cloudflare version 581. Do not commit edits directly to this branch.
- **`cloudflare-v581`** — Annotated Git tag pointing to the exact baseline commit for version 581.
- **`audit/v581-readiness`** — Working branch created from `production/v581` for production readiness investigations and approved changes.

## Repository Contents

- `backend/index.js` — Exact unmodified ES module bundle pulled from Cloudflare Workers API (`/content/v2`).
- `backend/index.js.sha256` — Standard `sha256sum`-compatible integrity checksum for `backend/index.js`.
- `metadata/deployment-v581.json` — Production deployment record confirming 100% traffic to version 581.
- `metadata/version-v581.json` — Version 581 runtime configuration, handlers, Durable Object exports, and binding definitions (no secret values).
- `metadata/integrity.json` — Machine-readable verification manifest.
- `.gitattributes` — Marks `backend/index.js` as `binary` so line-ending conversion never alters its SHA-256 on checkout.

## Verify Integrity Locally

Linux / macOS:
```bash
cd backend && sha256sum -c index.js.sha256
```

Windows PowerShell:
```powershell
(Get-FileHash -Algorithm SHA256 backend/index.js).Hash.ToLower()
# Expected: 17774c20428db8b2df8dab45bd4be3e97bf5b75e8dedf17bb36cb4c8067dadbb
```

## Security Notice

This repository contains **no** API keys, tokens, private keys, or secret binding values. Cloudflare `secret_text` bindings appear only by name and type in `metadata/version-v581.json`.
