# Research: sources/linux/tools/perf/tests/sigtrap.c

## Purpose
C unit test for SIGTRAP delivery through perf events, including overflow handling, signal metadata, and BPF interaction where enabled. It is compiled into the perf test binary or included by the perf test registry and uses the local test result convention from `tests.h`.

## Important APIs/data structures
- Key includes: `errno.h`, `stdint.h`, `stdlib.h`, `linux/hw_breakpoint.h`, `linux/string.h`, `pthread.h`, `signal.h`, `sys/ioctl.h`, `sys/syscall.h`, `unistd.h`, `cloexec.h`, `debug.h`, `event.h`, `tests.h`, `../perf-sys.h`, `bpf/btf.h`.
- Structs or struct declarations used here include `perf_event_attr`, `btf`.
- Important macros/constants include `NUM_THREADS`, `TEST_SIG_DATA`.
- Main helper/test functions include `btf__available`, `btf__exit`, `attr_has_sigtrap`, `kernel_with_sleepable_spinlocks`, `sigtrap_handler`, `run_test_threads`, `run_stress_test`, `test__sigtrap`.
- Registered suites: `sigtrap` as "Sigtrap".
- Perf/test framework APIs touched include `perf_event`, `TEST_ASSERT`, `TEST_FAIL`, `TEST_SKIP`, `TEST_OK`, `DEFINE_SUITE`, `signal`, `sigaction`, `ioctl`.

## Control flow
- The perf test runner calls the registered suite entry point. The test function creates or configures perf objects, exercises the target behavior, validates with assertions or explicit status checks, then releases allocated objects before returning `TEST_OK`, `TEST_FAIL`, or `TEST_SKIP`.

## Dependencies
- local perf util/test headers and the system headers listed above; kernel perf_event support and permissions for the event attributes under test; symbol resolution inputs such as kallsyms, vmlinux, or build-id data; POSIX process and signal behavior.

## Integration points
- Integrates with the central perf test registry through `struct test_suite` instances and `DECLARE_SUITE`/`DEFINE_SUITE` naming conventions.

## Risks
- test behavior can vary with kernel perf permissions and host hardware capabilities; signal timing can make failures intermittent if handlers or workload synchronization change; thread identifiers and reference ownership are easy to mishandle across map sharing tests.

## Test/build signals
- build signal is successful compilation into the perf test binary with all referenced local headers available; runtime signal is the suite returning `TEST_OK`; `TEST_SKIP` distinguishes unmet prerequisites from failures; assertion failures print debug context and return `TEST_FAIL`; event open, mmap, enable/disable, and sample consumption paths provide the main runtime validation.
