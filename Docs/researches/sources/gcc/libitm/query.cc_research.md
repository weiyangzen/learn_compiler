# Research: sources/gcc/libitm/query.cc

## Purpose
Implements small public query and version-reporting helpers for libitm.

## Important APIs/Data Structures
Exports `_ITM_versionCompatible`, `_ITM_libraryVersion`, `_ITM_inTransaction`, `_ITM_getTransactionId`, and `_ITM_error`. These consult `gtm_thr()`, `gtm_thread::nesting`, and `gtm_thread::state`.

## Control Flow
Version helpers return constants. Transaction queries inspect the current TLS thread object and report outside/retryable/irrevocable status or the active transaction ID. Under HTM fastpath, query calls abort hardware transactions because the state cannot be observed reliably.

## Dependencies
Depends on `libitm_i.h`, TLS accessors, and optional HTM helpers.

## Integration Points
Used directly by tests like `cancel.c` and `notx.c`, and potentially by user code or compiler-generated diagnostics paths.

## Risks
The HTM-specific abort-on-query behavior is intentionally conservative and may surprise callers expecting passive inspection. `_ITM_error` unconditionally aborts, so richer diagnostics must live elsewhere.

## Test/Build Signals
`notx.c` checks the non-transactional cases, while `cancel.c` checks that aborted/nested execution unwinds back to `outsideTransaction`.
