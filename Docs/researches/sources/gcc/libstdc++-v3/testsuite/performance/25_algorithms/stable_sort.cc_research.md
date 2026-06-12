# Research: sources/gcc/libstdc++-v3/testsuite/performance/25_algorithms/stable_sort.cc

## Purpose
Benchmarks one or more standard algorithms under the specific iterator, data-shape, or memory-limit setup encoded in the source.

## Important APIs/Data Structures
- Source-level operation keyword observed in the workload: `sort`.
- Source-level operation keyword observed in the workload: `stable_sort`.
- Source-level operation keyword observed in the workload: `copy`.
- Source-level operation keyword observed in the workload: `modify`.
- Direct performance labels are emitted with `report_performance(__FILE__, ...)` in this source.

## Control Flow
- Runs one or more timed sections separated by `clear_counters(...)` or distinct `report_performance(...)` calls.
- Observed labels in this file show the benchmark author intended multiple sub-cases rather than one opaque aggregate result.

## Dependencies
- Direct includes: `<vector>`, `<algorithm>`, `<testsuite_new_operators.h>`, `<testsuite_performance.h>`.
- Uses the libstdc++ testsuite performance harness for `time_counter`, `resource_counter`, and performance reporting.
- Depends on the testsuite new-operator limiter to constrain temporary allocations.

## Integration Points
- Participates in the libstdc++ testsuite as a narrow regression or microbenchmark source rather than an application-facing program.

## Risks
- Randomized or pseudo-random data generation can make results less reproducible unless the surrounding harness fixes seeds or environmental state.

## Test/Build Signals
- There are no file-local DejaGnu directives, so execution expectations mainly come from the surrounding testsuite harness.
- Direct `report_performance(__FILE__, ...)` calls are the primary runtime signal that a benchmark section completed.
- Observed direct report labels include `"reverse"`, `"forwards"`, `"random"`, `"bench 1 / 1 memory"`, `"bench 1 / 4 memory"`, `"bench 1 /64 memory"`.
