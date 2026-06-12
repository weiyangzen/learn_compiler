# Research: sources/llvm-project/compiler-rt/lib/msan/msan_chained_origin_depot.cpp

## Purpose
Wraps sanitizer_common `ChainedOriginDepot` for MSan origin-history storage.

## Important APIs/Data Structures
Owns a static `ChainedOriginDepot chainedOriginDepot`. Exposes `ChainedOriginDepotGetStats`, `ChainedOriginDepotPut`, `ChainedOriginDepotGet`, `ChainedOriginDepotBeforeFork`, and `ChainedOriginDepotAfterFork`.

## Control Flow
Calls are direct forwarding wrappers. `Put` stores or deduplicates a `(here_id, prev_id)` chain node and returns the chain id. `Get` retrieves the stored stack id and previous origin. Fork hooks lock and unlock the depot.

## Dependencies
Depends on `sanitizer_common/sanitizer_chained_origin_depot.h` and the declarations in `msan_chained_origin_depot.h`.

## Integration Points
`msan_origin.h` uses this depot when creating or walking chained origins. `msan_report.cpp` queries stats and decodes chains for reports. `msan_linux.cpp` includes the fork lock hooks with allocator and stack depot locking.

## Risks
Depot access must be fork-safe and consistent with stack depot IDs. Incorrect chain deduplication or retrieval would corrupt origin histories and report misleading storage traces.

## Test/Build Signals
Origin-tracking MSan tests and reports that include chained store histories validate behavior. `ReportStats` exposes unique history counts as a diagnostic signal.
