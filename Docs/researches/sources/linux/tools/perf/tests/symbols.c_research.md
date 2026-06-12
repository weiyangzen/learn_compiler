# Research: sources/linux/tools/perf/tests/symbols.c

## Purpose
C unit test for symbol APIs, especially vmlinux/kallsyms symbol matching and split kallsyms behavior. It is compiled into the perf test binary or included by the perf test registry and uses the local test result convention from `tests.h`.

## Important APIs/data structures
- Key includes: `linux/compiler.h`, `linux/string.h`, `sys/mman.h`, `limits.h`, `debug.h`, `dso.h`, `env.h`, `machine.h`, `thread.h`, `symbol.h`, `map.h`, `util.h`, `tests.h`.
- Structs or struct declarations used here include `test_info`, `dso_map`, `map`.
- Main helper/test functions include `init_test_info`, `exit_test_info`, `find_map_cb`, `get_test_dso_filename`, `create_map`, `test_dso`, `subdivided_dso_cb`, `process_subdivided_dso`, `test_file`, `test__symbols`.
- Registered suites: `symbols` as "Symbols".
- Perf/test framework APIs touched include `machine__`, `TEST_FAIL`, `TEST_SKIP`, `TEST_OK`, `DEFINE_SUITE`.

## Control flow
- The perf test runner calls the registered suite entry point. The test function creates or configures perf objects, exercises the target behavior, validates with assertions or explicit status checks, then releases allocated objects before returning `TEST_OK`, `TEST_FAIL`, or `TEST_SKIP`.

## Dependencies
- local perf util/test headers and the system headers listed above; symbol resolution inputs such as kallsyms, vmlinux, or build-id data.

## Integration points
- Integrates with the central perf test registry through `struct test_suite` instances and `DECLARE_SUITE`/`DEFINE_SUITE` naming conventions.
- Exercises shared perf utility layers rather than only isolated functions, so regressions may point to util, libperf, or kernel-facing behavior.

## Risks
- test behavior can vary with kernel perf permissions and host hardware capabilities; symbol availability differs across stripped builds, kernel configurations, and permission settings.

## Test/build signals
- build signal is successful compilation into the perf test binary with all referenced local headers available; runtime signal is the suite returning `TEST_OK`; `TEST_SKIP` distinguishes unmet prerequisites from failures.
