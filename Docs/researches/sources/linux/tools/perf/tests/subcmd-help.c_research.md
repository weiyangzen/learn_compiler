# Research: sources/linux/tools/perf/tests/subcmd-help.c

## Purpose
C unit test for subcmd help text formatting and command-list output behavior. It is compiled into the perf test binary or included by the perf test registry and uses the local test result convention from `tests.h`.

## Important APIs/data structures
- Key includes: `tests.h`, `linux/compiler.h`, `subcmd/help.h`.
- Structs or struct declarations used here include `test_case`, `test_suite`.
- Main helper/test functions include `test__load_cmdnames`, `test__uniq_cmdnames`, `test__exclude_cmdnames`, `test__exclude_cmdnames_no_overlap`.
- Explicit test cases: `load_cmdnames`, `uniq_cmdnames`, `exclude_cmdnames`, `exclude_cmdnames_no_overlap`.
- Perf/test framework APIs touched include `TEST_ASSERT`, `TEST_OK`, `TEST_CASE`.

## Control flow
- The perf test runner calls the registered suite entry point. The test function creates or configures perf objects, exercises the target behavior, validates with assertions or explicit status checks, then releases allocated objects before returning `TEST_OK`, `TEST_FAIL`, or `TEST_SKIP`.

## Dependencies
- local perf util/test headers and the system headers listed above.

## Integration points
- Integrates with the central perf test registry through `struct test_suite` instances and `DECLARE_SUITE`/`DEFINE_SUITE` naming conventions.

## Risks
- test behavior can vary with kernel perf permissions and host hardware capabilities.

## Test/build signals
- build signal is successful compilation into the perf test binary with all referenced local headers available; runtime signal is the suite returning `TEST_OK`; `TEST_SKIP` distinguishes unmet prerequisites from failures; assertion failures print debug context and return `TEST_FAIL`.
