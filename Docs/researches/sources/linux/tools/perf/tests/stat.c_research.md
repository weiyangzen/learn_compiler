# Research: sources/linux/tools/perf/tests/stat.c

## Purpose
C unit tests for stat event synthesis and round-trip processing of stat configuration and counter records. It is compiled into the perf test binary or included by the perf test registry and uses the local test result convention from `tests.h`.

## Important APIs/data structures
- Key includes: `linux/compiler.h`, `event.h`, `tests.h`, `stat.h`, `counts.h`, `debug.h`, `util/synthetic-events.h`.
- Important macros/constants include `HAS`.
- Main helper/test functions include `has_term`, `process_stat_config_event`, `test__synthesize_stat_config`, `process_stat_event`, `test__synthesize_stat`, `process_stat_round_event`, `test__synthesize_stat_round`.
- Registered suites: `synthesize_stat_config` as "Synthesize stat config", `synthesize_stat` as "Synthesize stat", `synthesize_stat_round` as "Synthesize stat round".
- Perf/test framework APIs touched include `perf_event`, `TEST_ASSERT`, `DEFINE_SUITE`.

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
