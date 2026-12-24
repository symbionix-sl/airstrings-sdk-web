# Changelog

All notable changes to `@airstrings/web` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.3.1] - 2026-12-24

### Fixed
- `strings:updated` now fires when strings load from the on-device cache, at startup and in `setLocale`. Before, a view that subscribed to the event could keep showing key names, or the previous language, when the server had no newer bundle.
- Overlapping `setLocale` calls keep the last requested locale. Before, a slower earlier call could overwrite it with its own strings.

## [1.3.0] - 2026-09-17

### Changed
- CDN-unreachable fallback: the SDK reads an optional fallback host from bootstrap (`fallback_base_url`). When one is configured, the first CDN attempt is bounded by a 5s deadline to response headers; on timeout, network error or HTTP 5xx the bundle is fetched once from the fallback host. 4xx, 304 and signature failures never fail over.
- The host that succeeded stays first for the rest of the session. Without a fallback host, behaviour is unchanged. Signature verification and the public API are unchanged.

## [1.2.1] - 2026-07-15

### Changed
- Document that `onExposure` dedupes once per session (not per screen view).

## [1.2.0] - 2026-07-15

### Added
- `onExposure(handler)` convenience alias for the `experiment:exposure` event.

## [1.1.0] - 2026-07-14

### Added
- String Variants: stable, stateless variant selection resolves each experiment's variant deterministically from a caller-supplied assignment id, with no server round-trip and no local state to persist.
- `setAssignmentId(id: string | null): void` — set (or clear, with `null`) the stable assignment id used to select experiment variants.
- `experiment:exposure` event carrying `ExposureEvent = { key, experimentId, variant, locale, assignmentId }` (all strings) — emitted when an experiment-backed string is served, so you can forward exposures to your own analytics.
- Signed-experiments verification: experiment definitions are covered by the bundle's Ed25519 signature and verified before use. On verification failure the SDK soft-fails to the base string values — experiment content is never served unverified, and the public API still never throws.

## [1.0.0] - 2026-07-13

First stable release. The public API is now frozen under Semantic Versioning: no breaking change ships without a major (2.0.0) bump. See the SDK stability and deprecation policy in `docs/contracts/sdk-requirements.md`.

### Changed

- Promoted to 1.0.0. No functional changes from 0.3.0 — this release marks the public API surface as stable.

## [0.3.0] - 2026-06-10

### Added
- Bundled fallback (seed): the SDK can serve published, signed bundles committed into the app repo, so cold starts with no network render real strings instead of key names (bundled-fallback contract v1).
- `seed` config option: pre-loaded bundle contents (parsed objects or raw JSON strings) supplied at build time — the browser path, no filesystem access.
- `seedDir` config option (Node only): seed directory override, or `false` to disable seeding entirely. When neither `seed` nor `seedDir` is given, Node builds probe `<cwd>/airstrings/bundles/` automatically.
- Every seed candidate runs the full verification pipeline (key_id lookup, Ed25519 signature, format_version), plus `project_id` and locale checks. Invalid seeds are rejected with `strings:error` and never cached.
- New error codes: `SEED_PROJECT_MISMATCH`, `SEED_LOCALE_MISMATCH`.
- Anti-downgrade extended to a three-way race between cache, seed, and network: highest verified revision wins; ties go to the cache; a winning seed is persisted through the normal cache-write path.

## [0.1.1] - 2026-04-07

### Changed
- CI: switched npm publishing to Trusted Publishing (OIDC) — no long-lived tokens.
- CI: bumped Node from 20 to 22 (current LTS).

## [0.1.0] - 2026-04-07

### Added
- Initial release of the AirStrings Web SDK.
- Fetches Ed25519-signed string bundles from the AirStrings CDN.
- Verifies signatures with `@noble/ed25519` against integrator-supplied public keys.
- Supports key rotation via multiple configured public keys (`key_id` lookup).
- Caches bundles in IndexedDB (browser) with automatic in-memory fallback (Node.js / SSR).
- Re-verifies cached bundles on load (defense in depth).
- Anti-downgrade protection: never replaces a higher-revision bundle with a lower one.
- ICU MessageFormat support via `intl-messageformat` (`format()` method).
- Visibility-based refresh in browsers (refreshes when document becomes visible).
- ETag-based conditional requests (`If-None-Match` / 304).
- Typed event emitter (`strings:updated`, `strings:error`).
- Dual ESM + CJS distribution with TypeScript declarations.
- Node.js 18+ and modern browsers (ES2020+).

[Unreleased]: https://github.com/symbionix-sl/airstrings-sdk-web/compare/v1.2.1...HEAD
[1.2.1]: https://github.com/symbionix-sl/airstrings-sdk-web/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/symbionix-sl/airstrings-sdk-web/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/symbionix-sl/airstrings-sdk-web/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/symbionix-sl/airstrings-sdk-web/compare/v0.3.0...v1.0.0
[0.3.0]: https://github.com/symbionix-sl/airstrings-sdk-web/compare/v0.1.2...v0.3.0
[0.1.1]: https://github.com/symbionix-sl/airstrings-sdk-web/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/symbionix-sl/airstrings-sdk-web/releases/tag/v0.1.0
