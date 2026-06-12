# Research: sources/llvm-project/compiler-rt/lib/rtsan/rtsan_stats.h

## Purpose
Declares RTSan statistics counter APIs.

## Important APIs/Data Structures
Declares `IncrementTotalErrorCount`, `IncrementUniqueErrorCount`, `IncrementSuppressedCount`, and `PrintStatisticsSummary` in namespace `__rtsan`.

## Control Flow
No executable flow is present. Implementations update atomics and print summaries.

## Dependencies
This header is self-contained.

## Integration Points
Included by `rtsan.cpp`, `rtsan_assertions.h`, and `rtsan_stats.cpp` to connect violation/suppression paths with counter storage.

## Risks
The interface exposes only increments and printing, which limits direct testing and reset between tests. Callers must know which counter corresponds to total versus de-duplicated reports.

## Test/Build Signals
Link success and runtime output under `print_stats_on_exit` validate the declarations.

