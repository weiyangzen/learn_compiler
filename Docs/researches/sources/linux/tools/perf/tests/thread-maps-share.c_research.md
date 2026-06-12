# Research: sources/linux/tools/perf/tests/thread-maps-share.c

## Purpose
C unit test for sharing and reference behavior of thread maps across evlists and evsels. It is compiled into the perf test binary or included by the perf test registry and uses the local test result convention from `tests.h`.

## Important APIs/data structures
- Key includes: `tests.h`, `machine.h`, `thread.h`, `debug.h`.
- Main helper/test functions include `test__thread_maps_share`.
- Registered suites: `thread_maps_share` as "Share thread maps".
- Perf/test framework APIs touched include `thread_map`, `machine__`, `TEST_ASSERT`, `DEFINE_SUITE`.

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
