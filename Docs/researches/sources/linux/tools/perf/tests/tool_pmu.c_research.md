# Research: sources/linux/tools/perf/tests/tool_pmu.c

## Purpose
C unit test for tool PMU event parsing and integration with evlist/evsel setup. It is compiled into the perf test binary or included by the perf test registry and uses the local test result convention from `tests.h`.

## Important APIs/data structures
- Key includes: `debug.h`, `evlist.h`, `parse-events.h`, `tests.h`, `tool_pmu.h`.
- Structs or struct declarations used here include `test_case`, `test_suite`.
- Main helper/test functions include `do_test`, `test__tool_pmu_without_pmu`, `test__tool_pmu_with_pmu`.
- Explicit test cases: `tool_pmu_without_pmu`, `tool_pmu_with_pmu`.
- Perf/test framework APIs touched include `evlist__new`, `evlist__delete`, `parse_event`, `TEST_FAIL`, `TEST_OK`, `TEST_CASE`.

## Control flow
- The perf test runner calls the registered suite entry point. The test function creates or configures perf objects, exercises the target behavior, validates with assertions or explicit status checks, then releases allocated objects before returning `TEST_OK`, `TEST_FAIL`, or `TEST_SKIP`.

## Dependencies
- local perf util/test headers and the system headers listed above; kernel perf_event support and permissions for the event attributes under test.

## Integration points
- Integrates with the central perf test registry through `struct test_suite` instances and `DECLARE_SUITE`/`DEFINE_SUITE` naming conventions.
- Exercises shared perf utility layers rather than only isolated functions, so regressions may point to util, libperf, or kernel-facing behavior.

## Risks
- test behavior can vary with kernel perf permissions and host hardware capabilities.

## Test/build signals
- build signal is successful compilation into the perf test binary with all referenced local headers available; runtime signal is the suite returning `TEST_OK`; `TEST_SKIP` distinguishes unmet prerequisites from failures.
