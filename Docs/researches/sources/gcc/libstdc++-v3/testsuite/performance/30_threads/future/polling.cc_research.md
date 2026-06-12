# Research: sources/gcc/libstdc++-v3/testsuite/performance/30_threads/future/polling.cc

## Purpose
Measures future polling overhead while multiple threads observe the same shared state.

## Important APIs/Data Structures
- Source-level operation keyword observed in the workload: `copy`.
- Source-level operation keyword observed in the workload: `wait_for`.
- Source-level operation keyword observed in the workload: `join`.
- Source-level operation keyword observed in the workload: `modify`.
- Direct performance labels are emitted with `report_performance(__FILE__, ...)` in this source.

## Control Flow
- Runs one or more timed sections separated by `clear_counters(...)` or distinct `report_performance(...)` calls.
- Launches poller threads first, times main-thread polling or readiness checks, then fulfills the promise and joins the background threads.
- The file emits a single direct performance label or an empty label string for its measured region.

## Dependencies
- Direct includes: `<future>`, `<thread>`, `<testsuite_performance.h>`.
- Uses the libstdc++ testsuite performance harness for `time_counter`, `resource_counter`, and performance reporting.
- Needs working thread support from the toolchain and runtime.

## Integration Points
- Participates in the libstdc++ testsuite as a narrow regression or microbenchmark source rather than an application-facing program.

## Risks
- The file is performance-focused and contains little or no direct postcondition checking, so correctness is mostly assumed from the underlying library APIs.

## Test/Build Signals
- There are no file-local DejaGnu directives, so execution expectations mainly come from the surrounding testsuite harness.
- Direct `report_performance(__FILE__, ...)` calls are the primary runtime signal that a benchmark section completed.
- Observed direct report labels include `""`.
