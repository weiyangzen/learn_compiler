# Research: sources/gcc/libstdc++-v3/testsuite/performance/28_regex/split_bfs.cc

## Purpose
Benchmarks regex compilation or tokenization behavior using either a shared regex helper or an inline pattern workload.

## Important APIs/Data Structures
- Source-level operation keyword observed in the workload: `copy`.
- Source-level operation keyword observed in the workload: `split`.
- Source-level operation keyword observed in the workload: `modify`.
- Direct performance labels are emitted with `report_performance(__FILE__, ...)` in this source.

## Control Flow
- Runs one or more timed sections separated by `clear_counters(...)` or distinct `report_performance(...)` calls.
- Delegates tokenization logic to the shared `split.h` helper and times only the driver-side expansion plus one `split(...)` call.
- The file emits a single direct performance label or an empty label string for its measured region.

## Dependencies
- Direct includes: `<testsuite_performance.h>`, `"split.h"`.
- Uses the libstdc++ testsuite performance harness for `time_counter`, `resource_counter`, and performance reporting.

## Integration Points
- Covers regex engine behavior directly, including internal configuration macros in the BFS/DFS split pair.

## Risks
- The file is performance-focused and contains little or no direct postcondition checking, so correctness is mostly assumed from the underlying library APIs.

## Test/Build Signals
- There are no file-local DejaGnu directives, so execution expectations mainly come from the surrounding testsuite harness.
- Direct `report_performance(__FILE__, ...)` calls are the primary runtime signal that a benchmark section completed.
- Observed direct report labels include `""`.
