# Research: sources/linux/tools/perf/tests/thread-map.c

## Purpose
C unit tests for thread-map creation, lookup, removal, comm handling, and synthetic event generation. It is compiled into the perf test binary or included by the perf test registry and uses the local test result convention from `tests.h`.

## Important APIs/data structures
- Key includes: `stdlib.h`, `string.h`, `sys/types.h`, `unistd.h`, `sys/prctl.h`, `tests.h`, `thread_map.h`, `debug.h`, `event.h`, `util/synthetic-events.h`, `perf/event.h`, `internal/threadmap.h`.
- Structs or struct declarations used here include `perf_sample`, `perf_tool`, `machine`.
- Important macros/constants include `NAME`, `NAMEUL`.
- Main helper/test functions include `test__thread_map`, `process_event`, `test__thread_map_synthesize`, `test__thread_map_remove`.
- Registered suites: `thread_map` as "Thread map", `thread_map_synthesize` as "Synthesize thread map", `thread_map_remove` as "Remove thread map".
- Perf/test framework APIs touched include `thread_map`, `perf_event`, `TEST_ASSERT`, `DEFINE_SUITE`, `prctl`.

## Control flow
- The perf test runner calls the registered suite entry point. The test function creates or configures perf objects, exercises the target behavior, validates with assertions or explicit status checks, then releases allocated objects before returning `TEST_OK`, `TEST_FAIL`, or `TEST_SKIP`.

## Dependencies
- local perf util/test headers and the system headers listed above; thread-map and CPU-map utilities from perf/libperf.

## Integration points
- Integrates with the central perf test registry through `struct test_suite` instances and `DECLARE_SUITE`/`DEFINE_SUITE` naming conventions.
- Exercises shared perf utility layers rather than only isolated functions, so regressions may point to util, libperf, or kernel-facing behavior.

## Risks
- test behavior can vary with kernel perf permissions and host hardware capabilities; thread identifiers and reference ownership are easy to mishandle across map sharing tests.

## Test/build signals
- build signal is successful compilation into the perf test binary with all referenced local headers available; runtime signal is the suite returning `TEST_OK`; `TEST_SKIP` distinguishes unmet prerequisites from failures; assertion failures print debug context and return `TEST_FAIL`.
