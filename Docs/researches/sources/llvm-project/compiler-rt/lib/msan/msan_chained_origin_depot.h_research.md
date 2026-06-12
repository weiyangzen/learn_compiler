# Research: sources/llvm-project/compiler-rt/lib/msan/msan_chained_origin_depot.h

## Purpose
Declares the MSan wrapper API for chained origin history storage.

## Important APIs/Data Structures
Declares `ChainedOriginDepotGetStats`, `ChainedOriginDepotPut`, `ChainedOriginDepotGet`, `ChainedOriginDepotBeforeFork`, and `ChainedOriginDepotAfterFork`. The key logical data structure is a mapping from `(StackDepot ID for current store, previous origin ID)` to a compact chained-origin ID.

## Control Flow
The header defines no implementation, but its comments describe the call contract: `Put` may return an existing ID for duplicate entries, and `Get` returns the stored StackDepot ID while writing the previous origin ID through an out parameter.

## Dependencies
Includes sanitizer_common definitions for integer types and `StackDepotStats`.

## Integration Points
Used by `msan_origin.h` to implement `Origin::CreateChainedOrigin` and `Origin::getNextChainedOrigin`, by reporting to print histories, and by fork handling to stabilize depot state.

## Risks
Callers must pass valid origin IDs and handle deduplication. The API assumes the returned chained IDs fit within MSan origin bit fields defined in `msan_origin.h`.

## Test/Build Signals
Compile-time users are origin and report code. Runtime validation appears through origin-history tests, fork behavior, and `ReportStats` output.
