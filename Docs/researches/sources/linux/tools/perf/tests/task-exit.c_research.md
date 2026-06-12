# Research: sources/linux/tools/perf/tests/task-exit.c

## Purpose
C unit test for task-exit event generation and consumption around forked workload termination. It is compiled into the perf test binary or included by the perf test registry and uses the local test result convention from `tests.h`.

## Important APIs/data structures
- Key includes: `debug.h`, `evlist.h`, `evsel.h`, `target.h`, `thread_map.h`, `tests.h`, `util/mmap.h`, `errno.h`, `signal.h`, `linux/string.h`, `perf/cpumap.h`, `perf/evlist.h`, `perf/mmap.h`.
- Structs or struct declarations used here include `test_case`, `test_suite`.
- Main helper/test functions include `sig_handler`, `workload_exec_failed_signal`, `test__task_exit`.
- Explicit test cases: `task_exit`.
- Perf/test framework APIs touched include `evlist__new`, `evlist__open`, `evlist__mmap`, `evlist__delete`, `thread_map`, `perf_event`, `TEST_CASE`, `fork`, `signal`.

## Control flow
- The perf test runner calls the registered suite entry point. The test function creates or configures perf objects, exercises the target behavior, validates with assertions or explicit status checks, then releases allocated objects before returning `TEST_OK`, `TEST_FAIL`, or `TEST_SKIP`.

## Dependencies
- local perf util/test headers and the system headers listed above; kernel perf_event support and permissions for the event attributes under test; thread-map and CPU-map utilities from perf/libperf; POSIX process and signal behavior.

## Integration points
- Integrates with the central perf test registry through `struct test_suite` instances and `DECLARE_SUITE`/`DEFINE_SUITE` naming conventions.
- Exercises shared perf utility layers rather than only isolated functions, so regressions may point to util, libperf, or kernel-facing behavior.

## Risks
- test behavior can vary with kernel perf permissions and host hardware capabilities; signal timing can make failures intermittent if handlers or workload synchronization change; thread identifiers and reference ownership are easy to mishandle across map sharing tests.

## Test/build signals
- build signal is successful compilation into the perf test binary with all referenced local headers available; runtime signal is the suite returning `TEST_OK`; `TEST_SKIP` distinguishes unmet prerequisites from failures; event open, mmap, enable/disable, and sample consumption paths provide the main runtime validation.
