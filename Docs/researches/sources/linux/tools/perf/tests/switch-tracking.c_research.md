# Research: sources/linux/tools/perf/tests/switch-tracking.c

## Purpose
C unit test for context-switch tracking events, mmap consumption, and sample ordering across enabled/disabled tracking. It is compiled into the perf test binary or included by the perf test registry and uses the local test result convention from `tests.h`.

## Important APIs/data structures
- Key includes: `sys/time.h`, `sys/prctl.h`, `errno.h`, `limits.h`, `time.h`, `stdlib.h`, `linux/zalloc.h`, `linux/err.h`, `perf/cpumap.h`, `perf/evlist.h`, `perf/mmap.h`, `debug.h`, `parse-events.h`, `evlist.h`, `evsel.h`, `thread_map.h`.
- Structs or struct declarations used here include `switch_tracking`, `event_node`.
- Main helper/test functions include `spin_sleep`, `check_comm`, `check_cpu`, `process_sample_event`, `process_event`, `add_event`, `free_event_nodes`, `compar`, `process_events`, `test__switch_tracking`.
- Registered suites: `switch_tracking` as "Track with sched_switch".
- Perf/test framework APIs touched include `evlist__new`, `evlist__open`, `evlist__mmap`, `evlist__delete`, `evsel__`, `parse_event`, `thread_map`, `perf_event`, `DEFINE_SUITE`, `system`, `prctl`.

## Control flow
- The perf test runner calls the registered suite entry point. The test function creates or configures perf objects, exercises the target behavior, validates with assertions or explicit status checks, then releases allocated objects before returning `TEST_OK`, `TEST_FAIL`, or `TEST_SKIP`.

## Dependencies
- local perf util/test headers and the system headers listed above; kernel perf_event support and permissions for the event attributes under test; thread-map and CPU-map utilities from perf/libperf; stable time parsing or clock behavior.

## Integration points
- Integrates with the central perf test registry through `struct test_suite` instances and `DECLARE_SUITE`/`DEFINE_SUITE` naming conventions.
- Exercises shared perf utility layers rather than only isolated functions, so regressions may point to util, libperf, or kernel-facing behavior.

## Risks
- test behavior can vary with kernel perf permissions and host hardware capabilities; allocation and cleanup paths must stay paired to avoid leaks in repeated test runs; thread identifiers and reference ownership are easy to mishandle across map sharing tests.

## Test/build signals
- build signal is successful compilation into the perf test binary with all referenced local headers available; runtime signal is the suite returning `TEST_OK`; `TEST_SKIP` distinguishes unmet prerequisites from failures; event open, mmap, enable/disable, and sample consumption paths provide the main runtime validation.
