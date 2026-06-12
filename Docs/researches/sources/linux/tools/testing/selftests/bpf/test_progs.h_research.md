# Research: sources/linux/tools/testing/selftests/bpf/test_progs.h

## Purpose
`test_progs.h` is the shared public contract for BPF `prog_tests` user-space tests. It exposes the global runner environment, subtest lifecycle APIs, assertion/checking macros, worker message structures, utility declarations, and skeleton-test loader helpers used by individual test files.

## Important APIs/data structures
Core structures include `struct test_filter`, `struct test_filter_set`, and `struct test_selector` for test/subtest filtering; `struct subtest_state` and `struct test_state` for per-test logs and counters; and `struct test_env` for global runner state. `enum msg_type` and `struct msg` define the fixed-size IPC protocol between the main runner and worker processes. Assertion macros include `CHECK`, `CHECK_FAIL`, `ASSERT_TRUE`, `ASSERT_EQ`, `ASSERT_OK`, `ASSERT_ERR`, pointer/fd variants, and `SYS` helpers. Utility declarations include cgroup join, map lookup, stack/map comparison, sysctl writes, BPF tramp-link queries, namespace helpers, and `RUN_TESTS(skel)` for loader-based skeleton tests.

## Control flow
This header does not execute code by itself, but it shapes how test code reports status. A test calls `test__start_subtest()` or `test__start_subtest_with_desc()` before optional subcases, uses assertion macros to increment runner errors through `test__fail()`, may call `test__skip()`, and relies on `test_progs.c` to close any active subtest. Worker messages serialize top-level and subtest completion plus log chunks.

## Dependencies
It includes broad Linux networking, BPF, perf, socket, pthread, and libbpf headers, plus local `test_iptunnel_common.h`, `bpf_util.h`, `trace_helpers.h`, and `testing_helpers.h`. It assumes kernel-style integer aliases and libbpf object/link/map types are available.

## Integration points
Almost every `prog_tests` source includes this header. It also bridges to generated skeleton tests through `test_loader`, `skel_elf_bytes_fn`, `RUN_TESTS`, and `validate_msgs()`. Architecture-specific `SYS_NANOSLEEP_KPROBE_NAME` and the `BPF_TESTMOD_TEST_FILE` constant connect tests to kernel symbol names and the test module sysfs/debug interface.

## Risks
The macros evaluate expressions inside compound statement expressions, so portability is GNU C-specific. Many assertions print and mutate global runner state, which assumes they run under `test_progs.c`. `struct msg` is an ABI between forked processes in the same binary; changing field sizes such as `MAX_LOG_TRUNK_SIZE` or `MAX_SUBTEST_NAME` affects IPC behavior. Including many system headers can create macro/type conflicts.

## Test/build signals
Compilation validates this contract through all `prog_tests` users. Runtime signals are assertion messages emitted as `...:FAIL:...`, subtest result lines, and runner summaries. Header misuse usually appears as missing symbol/link errors against `test_progs.c` or incorrect subtest accounting in the main runner output.
