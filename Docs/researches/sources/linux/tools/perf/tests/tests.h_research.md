# Research: sources/linux/tools/perf/tests/tests.h

## Purpose
Central perf test framework header defining test result codes, suite/case structures, declaration macros, and workload registration helpers. It is compiled into the perf test binary or included by the perf test registry and uses the local test result convention from `tests.h`.

## Important APIs/data structures
- Key includes: `stdbool.h`, `util/debug.h`.
- Structs or struct declarations used here include `test_suite`, `test_case`, `thread`, `perf_sample`, `test_workload`.
- Important macros/constants include `TESTS_H`, `TEST_ASSERT_VAL`, `TEST_ASSERT_EQUAL`, `DECLARE_SUITE`, `TEST_CASE`, `TEST_CASE_REASON`, `TEST_CASE_EXCLUSIVE`, `TEST_CASE_REASON_EXCLUSIVE`, `DEFINE_SUITE`, `DEFINE_SUITE_EXCLUSIVE`, `BP_SIGNAL_IS_SUPPORTED`, `DECLARE_WORKLOAD`, `DEFINE_WORKLOAD`.
- Main helper/test functions include `test__arch_unwind_sample`.
- Perf/test framework APIs touched include `evsel__`, `parse_event`, `perf_evsel`, `thread_map`, `perf_event`, `TEST_ASSERT`, `TEST_FAIL`, `TEST_SKIP`, `TEST_OK`, `DEFINE_SUITE`, `TEST_CASE`, `openat`, `signal`.

## Control flow
- Provides declarations and macros rather than runtime flow: suites use `TEST_CASE` variants to populate arrays, and assertion macros return `TEST_FAIL` immediately when a condition is false.

## Dependencies
- local perf util/test headers and the system headers listed above; kernel perf_event support and permissions for the event attributes under test; thread-map and CPU-map utilities from perf/libperf; symbol resolution inputs such as kallsyms, vmlinux, or build-id data; POSIX process and signal behavior; stable time parsing or clock behavior.

## Integration points
- Integrates with the central perf test registry through `struct test_suite` instances and `DECLARE_SUITE`/`DEFINE_SUITE` naming conventions.
- Included by most perf tests; changes here affect suite registration, assertion behavior, and workload declarations across the test binary.
- Exercises shared perf utility layers rather than only isolated functions, so regressions may point to util, libperf, or kernel-facing behavior.

## Risks
- test behavior can vary with kernel perf permissions and host hardware capabilities; signal timing can make failures intermittent if handlers or workload synchronization change; thread identifiers and reference ownership are easy to mishandle across map sharing tests; symbol availability differs across stripped builds, kernel configurations, and permission settings.

## Test/build signals
- build signal is successful compilation into the perf test binary with all referenced local headers available; assertion failures print debug context and return `TEST_FAIL`.
