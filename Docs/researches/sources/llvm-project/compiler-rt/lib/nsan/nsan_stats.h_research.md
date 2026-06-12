# Research: sources/llvm-project/compiler-rt/lib/nsan/nsan_stats.h

## Purpose
This header declares NSan statistics collection for checks, warnings, and load-tracking events.

## Important APIs/Data Structures
`CheckTypeT` enumerates check categories: unknown, return, argument, load, store, vector insert, user, fcmp, and max sentinel. `Stats` exposes `AddCheck`, `AddWarning`, `AddInvalidLoadTrackingEvent`, `AddUnknownLoadTrackingEvent`, and `Print`.

Internally, `Stats` uses sanitizer `AddrHashMap`, `InternalMmapVectorNoCtor`, and `Mutex` to map stack/check keys to aggregate counters. `CheckAndWarningsValue` tracks stack ID, check type, check count, warning count, and max relative error. `LoadTrackingValue` tracks invalid and unknown load counts.

## Control Flow
The header declares behavior but does not implement it. Callers record events at instrumentation check sites and later print aggregate summaries.

## Dependencies
It depends on sanitizer address hash maps, internal definitions, and mutex primitives.

## Integration Points
`nsan.cpp` records checks and warnings when enabled by flags. Load validation records invalid/unknown type events. `nsan_stats.cpp` implements storage and printing. `__nsan_print_accumulated_stats` and exit hooks expose output.

## Risks
Stats collection can be hot-path overhead if enabled broadly. The key scheme must stay aligned with `CheckTypeT::kMaxCheckType`, and stack depot use assumes valid unwinding state.

## Test/Build Signals
Compilation validates enum and method availability. Runtime signals include correct printed aggregation under `enable_check_stats`, `enable_warning_stats`, and `enable_loadtracking_stats`.
