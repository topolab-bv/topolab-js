# Changelog

## Unreleased
### Changed
- **Download links need your API key.** The links `download()` and
  `downloadArchive()` follow (the file and its documents) are now URLs on the
  API, no longer signed storage URLs. They are fetched with `X-API-Key`, only
  when the link's origin equals the `baseUrl` origin; a link to another host,
  or a redirect to one, never gets the key (redirects are followed by hand, and once a hop has left the API's origin no later hop carries it, even one back on that origin).
  A refused link throws a typed error carrying `LINK_WRONG_CALLER`,
  `LINK_NOT_CHARGED`, `LINK_NOT_FOUND` or `LINK_EXPIRED` as `.code`. Links
  expire after 10 minutes. Patch release.
- **Breaking: coordinate rows are flat.** `ds.coordinates()` follows the API's
  new row: each `CoordinateRow` is the free sample's row for your tier plus the
  record's `id`, with the dataset's columns on the row itself (`row.city`, was
  `row.metadata.city`). `latitude` and `longitude` are numbers (were decimal
  strings) or `null`, `geo_type` is the served geometry's type (`"POINT"`), and
  `geometry` is a GeoJSON Point (was `location`). `metadata` and `location` are
  gone. The row's keys keep the API's column order. `CoordinateGeometry` is now
  the Point type. Needs an API that serves flat rows; pre-1.0, so this is a
  minor release.
- The API-key add-on refusal `ADDON_REQUIRED` (403) is recognised by its code: the add-on is read from `details.addon` (`api_access` reads as `api-access`) and the message is ignored. The message match stays only as a fallback for older servers and goes when the server always sends the code.
- The Advanced refusal is recognised by the error envelope's `code`
  (`ADVANCED_REQUIRED`, or the old `HIGH_VALUE_DATA_REQUIRED` in `code` or
  `legacyCode`), not by message prose: it is an `AddonRequiredError` with
  `.addon === "advanced"`. The old slug `high-value-data` is no longer reported
  (a message that names it reads as `advanced`). The message match stays only
  for the API-key guards' add-on 403, which carries no string code.
- `download()` writes the build's documents the link route names beside the
  file: `<path>.columns.json` and `<path>.notices/<name>`, fetched like the file,
  without `X-API-Key`. A notice whose name is not a plain file name is skipped;
  a document that cannot be fetched fails the call. `downloadArchive()` writes
  the zip only, which holds them.
- `download()` and `downloadArchive()` (`@topolab/sdk/node`) fetch files through
  the link route, `POST /v1/dataset/{table}/exports`: `download()` asks for the
  current month's file (`bundle: "file"`), `downloadArchive()` for one month's
  zip (`month`, `bundle: "zip"`). A 200 names a 10-minute signed link, fetched
  with a plain `fetch(url)` that sends neither `X-API-Key` nor `Accept`. A 202
  means the file is being prepared: the SDK waits `retryAfterSeconds` (at least
  1 second, 5 when absent) and asks again, for at most 30 minutes, then throws a
  `ServerError` with `code === "FILE_PREPARING"` and `details.build`. An
  `AbortSignal` also ends the wait.
- A 404 or 405 from the link route (a server without it) falls back, on that
  call only, to the old route (`GET .../files/{format}` or
  `GET .../archives/{month}/{format}`) with today's behaviour and retries. 402,
  403 and 5xx answers from the link route are thrown, never a fallback.
- An error while fetching the signed link is thrown with the class of its status
  and a message that does not repeat the storage host's body.
- A connection error or timeout on the signed fetch never carries the link's
  query (its signature), also where a runtime's `fetch` quotes the URL in its
  own error, and also when the storage host redirected to a second signed link:
  the query of any URL the error quotes is removed.
- `sample()` and `toGeoJSON()` are unchanged.
- The docs no longer mention a gzip archive: archives are zips.
- Tier words: the coordinate rows' `metadata` doc says "columns marked Advanced
  on the dataset page" instead of naming high-value fields, and names no plan.
- `docs/errors.md` lists `FILE_PREPARING`, `FILE_BUILD_FAILED` and
  `FILE_TOO_LARGE`.
- The staging base URL is now `https://api.topolab.dev` (was
  `https://api-staging.topolab.nl`). `environment: "staging"` resolves to it.

## [0.2.1]
### Fixed
- `statusCode` now follows `status`: it is an enumerable own accessor, so assigning
  either one changes both, and loggers and `JSON.stringify` still see it.
- `InsufficientCreditsError.required` / `.available` are set only when the 402's
  `details` values are finite numbers; anything else leaves them `undefined`.
- An HTTP-date `Retry-After` header made the retry delay `NaN`, so the retry ran
  at once. It is now read as a date, and an unparseable header is ignored.

### Changed
- 429 handling follows the engine's `RATE_LIMIT_EXCEEDED` and
  `USAGE_QUOTA_EXCEEDED` codes. The wait is read from the `Retry-After` header,
  then `details.retryAfter`, then the older top-level `retryAfter`;
  `RateLimitError.retryAfter` and the retry delay use the same rule, exported as
  `retryAfterSeconds(headers, body)`.
- `docs/errors.md` lists both 429 codes and their `details`.
- `docs/errors.md` names the chat API's stream error codes in upper-snake case
  (`AI_BUSY`, `AI_INTERRUPTED`, `AI_CANCELLED`), matching the engine, which
  renamed every chat error code from lower-snake.

## [0.2.0]
### Changed
- **Errors expose `status`, `code` and `details`.** The engine's error envelope
  now carries a string `code` when the error has its own (upper-snake, such as
  `SPENDING_LIMIT_EXCEEDED`), and otherwise the numeric HTTP status, so `code` no
  longer always equals the status.
  - `TopolabError.code` is `ErrorCode` (`string | number`, exported); it falls back
    to the HTTP status when the body has no usable code.
  - `TopolabError.status` is the HTTP status of the response. `statusCode` is kept
    with the same value, and the constructor still accepts `{ statusCode }`.
  - `TopolabError.details` is the envelope's allow-listed `details` object.
  - Error classes are still chosen from the HTTP status: a 403 with
    `SPENDING_LIMIT_EXCEEDED` is an `AccessDeniedError`.
  - `docs/errors.md` lists the known string codes and what they mean.
  - `TopolabErrorOptions` is exported for code that constructs SDK errors.

### Added
- `tl.datasets.owned({limit, offset})` and `tl.datasets.iterOwned({pageSize, totalLimit})` —
  list the datasets your organization licences, or stream every one with
  transparent offset paging.
- `ds.archives()` — monthly snapshots available to you, newest month first,
  already filtered to your retention window.
- `downloadArchive(ds, path, {month, format})` in `@topolab/sdk/node` — stream one
  monthly archive to disk. `month` takes `latest`, `YYYY-MM` or `YYYY-MM-DD` and is
  validated as a real calendar value (leap years included) before the request is sent.
- `ds.coordinates({limit, offset})` — raw rows with their attribute bag; the paging
  facts are read from the `X-Total-Count` / `X-Returned-Count` / `X-Offset` headers,
  with safe fallbacks when they are missing. `latitude` / `longitude` stay strings.
- `tl.sql(query, {maxRows})` — one read-only SELECT across the datasets you licence
  (Enterprise `sql-access` entitlement). Transport now supports POST with a JSON body.
- `QueryTimeoutError` for 408 (a SQL query past the server statement timeout).
- Types: `OwnedDataset`, `OwnedDatasets`, `OwnedQuery`, `IterOwnedQuery`, `Archive`,
  `CoordinateRow`, `CoordinatePage`, `CoordinatesQuery`, `SqlResult`.

### Fixed
- `AddonRequiredError` was unreachable: the add-on match used a `\w+` capture,
  which stops at the hyphen in slugs such as `api-access`, so every add-on 403 was
  downgraded to `AccessDeniedError`. Both real message shapes now resolve, and
  `.addon` is normalised to the slug (`api-access`, `archived-data`, …).
- Error `.requestId` falls back to the envelope's `requestId` when the
  `X-Request-Id` header is absent. The envelope has no `statusCode` field, so error
  mapping continues to branch on the HTTP status.

## [0.1.0] - initial preview
- `Client` over native `fetch` (Node 18+ and modern browsers/edge).
- Dataset catalog, metadata, sample, bulk GeoJSON.
- OGC spatial `items()` with slug→collection resolution and `iterItems()` async iterator.
- Node-only streaming `download()` via `@topolab/sdk/node`.
- Typed error hierarchy with retry/backoff.
