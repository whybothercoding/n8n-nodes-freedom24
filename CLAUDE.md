# n8n-nodes-freedom24

Published n8n community node (`@indiegoweb/n8n-nodes-freedom24`) for the Freedom24/Tradernet trading API; workflow node and AI-agent tool (`usableAsTool: true`). It is the execution venue for the personal trading system (`~/Documents/misc/investing-private`, whose firewall rules apply to that side), so **real orders move through it**. This file's facts override the entity and root tiers.
History (Creator Portal credential-testing evidence, rename/first-publish notes, 2026-09 audit write-ups): `docs/context-history.md`.

## Map (non-obvious parts)

- `descriptions/` — per-resource properties. Each resource owns its own copies of shared-name fields (Ticker, Confirm, Dry Run) scoped to exactly its operations; one shared field with a show/hide matrix caused the original `displayOptions` leakage bugs.
- `actions/` — one handler per resource plus `router.ts`, the single dispatch point and the only place `PayloadValidationError` becomes a `NodeOperationError` with `itemIndex`.
- `transport/` — `signing.ts` (pure HMAC), `request.ts` (`makeRequest`), `session.ts` (User Login). `helpers/` — pure builders/guards that never touch `IExecuteFunctions` (unit-testable). `credentials/` — `Freedom24Api` (API key + HMAC), `Freedom24UserApi` (session login). `test/` mirrors `nodes/Freedom24/`.

## Commands

- `npm run typecheck` uses `tsconfig.test.json` (covers `test/`); root `tsconfig.json` covers only `nodes/` + `credentials/` and is what `npm run build` uses.
- `rm -rf dist .tsbuildinfo` before `npm run build` when `dist/` exists: the incremental cache can emit zero `.js` files while printing "Build successful". Confirm with `find dist -name "*.js" | wc -l`.
- Unit tests are offline (Vitest). For what they can't reach (real HTTP, n8n's parameter-visibility engine): build, copy `dist/` + `package.json` to a test n8n instance, run a manual-trigger workflow.

## Node type strings

Installed under `~/.n8n/custom/`: `CUSTOM.freedom24` (n8n's `CustomDirectoryLoader` hardcodes `CUSTOM` for that folder). Installed via Community Nodes: `@indiegoweb/n8n-nodes-freedom24.freedom24`. The wrong string fails activation with `Unrecognized node type` while the icon loads, which reads like a broken install.

## Conventions

- Tabs, single quotes. Explicit types: `IDataObject` for payloads, `JsonObject` for n8n error classes, `INodeProperties` for fields. Imports: `n8n-workflow`, stdlib, local. Resource → Operation pattern: every field carries `displayOptions`; Resource and Operation use `noDataExpression: true`.
- Errors: pure helpers throw `PayloadValidationError` (`helpers/payloads.ts`); `router.ts` translates it. `parseJsonParam`/`parseJsonArrayParam` (`helpers/parse.ts`) take `(node: INode, itemIndex, ...)` and throw `NodeOperationError` directly (the portal linter flags a domain-error class thrown inside `catch`). Direct throws in actions: `NodeOperationError` with `{ itemIndex: i }`.
- Only `makeRequest` builds a `NodeApiError` from a raw HTTP failure; every catch-all rewraps with `new NodeApiError(this.getNode(), error as JsonObject, ...)` instead of rethrowing.
- The Creator Portal scan (`@n8n/scan-community-package`) is stricter than `npm run lint` and ignores `eslint-disable` comments (`allowInlineConfig: false`); `require-node-api-error` flags any `throw` in a `catch` that isn't a fresh `new NodeApiError/NodeOperationError`. Before publishing, call `analyzePackage` from `@n8n/scan-community-package/scanner/scanner.mjs` against the working tree.
- `eslint.config.mjs` stays byte-identical to the `@n8n/node-cli` template (`n8n.strict: true` diffs it). For a genuine exemption use inline `// eslint-disable-next-line <rule>` with a one-line reason.
- No retry/backoff: `setTimeout`/`setInterval` are banned in sandboxed community nodes, and a same-tick 429 retry just hits the limit again.
- Dependency holds: `typescript` 5.9.3 (TS 7 crashes the bundled `@typescript-eslint`, peer `<6.1`) and `eslint` 9.39.5 (ESLint 10 crashes `eslint-plugin-n8n-nodes-base` 1.x). Check against the current `@n8n/node-cli` before bumping.
- No `overrides` in `package.json` to clear `npm audit` (`no-overrides-field` is ERROR-level and overrides don't affect an installed community node); remaining moderate findings sit in `@n8n/node-cli`'s dev subtree.
- `engines.node` stays `>=20.0.0` (runtime = Node bundled in the live n8n image); tracked variant `n8n_node_package_engines_node` in `~/Documents/reference/systems/npm-dependency-policy/variants.yaml`. Before editing `ci.yml`, `publish.yml`, `allowScripts` or `engines`, read that system's `CONTRACT.md` (and `n8n-node-package-skeleton`).

## Trading safety

- Every state-changing operation needs `confirm` and `dryRun` toggles: gate with `requireConfirmed()` (`helpers/guard.ts`), have `dryRun` return the payload without sending, add the operation to its resource's `buildConfirmAndDryRun(...)` list.
- `dynamic.call` runs arbitrary commands, so it uses `looksLikeMutatingCommand()` (`helpers/mutation.ts`), a prefix heuristic. Add the prefix of any new mutating Tradernet command; keep it biased toward over-blocking.
- Property descriptions must be clear enough for an LLM; ticker fields state the format (`AAPL.US`).

## API facts

- Every call goes through `makeRequest(this, command, params, auth, strategy)`; `strategy` is mandatory: `'fixedV2'` for `putTradeOrder`, `putStopLoss`; `'fixedV1'` for `delTradeOrder`, watchlist mutations, `togglePriceAlert`; `'auto'` for reads and `dynamic.call`, which falls back to the wrapped `q`-param form only on an unambiguous 404 or `{error: "Command not found"}`, never on a 5xx/timeout (a mutation may already have executed).
- Under header-HMAC auth both fixed strategies resolve to `freedom24.com/api/{command}`. `/api/v2/cmd/{command}` returns "Invalid signature provided" for every command (live-verified 2026-09-11): don't reintroduce it.
- The HMAC path uses `freedom24.com`; `session.ts` and `methods/credentialTest.ts` (User Login only) stay on `tradernet.com`. Verify against the live API before changing either.
- Real command names: `putTradeOrder` (place), `delTradeOrder` (cancel), `putStopLoss`. `putOrderV2` and `deleteOrder` don't exist.
- Tradernet answers failures with HTTP 200 and an `{error}`/`{errMsg}` body; `makeRequest` checks the body on every response, so every new call path must go through it.
- User Login is form-urlencoded (not JSON) and reads the `SID` cookie. SMS/2FA accounts are unsupported and throw a clear message.
- Credential tests: `Freedom24Api` uses a declarative `test:` plus function `authenticate`. `Freedom24UserApi` keeps a custom `testedBy` because a wrong password still returns HTTP 200 with a varying `{error}` message and a session cookie, which declarative rules can't match. Don't convert it.

## Adding an operation

1. Properties in `descriptions/<Resource>.description.ts`, scoped to that resource and operation only.
2. If it mutates, add it to the resource's `buildConfirmAndDryRun(...)` list.
3. Non-trivial payload construction goes in a pure builder in `helpers/payloads.ts` with a test in `test/helpers/payloads.test.ts`.
4. Add the branch to `actions/<resource>.ts`: read params, call the builder, gate with `requireConfirmed()` if mutating, call `makeRequest` with an explicit `strategy`.

## Releasing

Push tag `vX.Y.Z` (must equal `package.json` version); `publish.yml` publishes via npm trusted publishing (OIDC) after lint, typecheck, build, test. `~/Documents` is iCloud-synced: quick successive `git tag` writes can leave a duplicate ref like `.git/refs/tags/v0.2.1 2`, which breaks `git fetch` / `git ls-remote --tags`: delete any tag-ref file with a trailing ` 2`/` 3`.

## Open items

- Confirm the 0.2.6 mutating-endpoint fix live: `Order.updateProtection` (`putStopLoss`) and place/cancel via the disposable T09 test workflow in the trading system against the real account (CHANGELOG 0.2.6 lists it as next; completion unrecorded).
- Re-check the dependency holds and moderate `npm audit` findings against the current `@n8n/node-cli` (0.50.x; last verified on 0.47.2).

## Done when

`npm run build` (clean `dist/`, `.js` count checked), `lint`, `typecheck`, `test` pass. Mutating operations have `confirm`/`dryRun` and an explicit `strategy`; Creator Portal scan clean for error-handling changes. Static assets (SVG, JSON) are copied to `dist/`; anything unit tests can't reach was checked on a live n8n. Version bumped to match the tag when releasing.
