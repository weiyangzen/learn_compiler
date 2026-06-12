# Research: sources/linux/tools/testing/selftests/bpf/test_progs.c

## Purpose
`test_progs.c` is the main user-space runner for the BPF `prog_tests` selftest suite. It discovers weakly linked test entry points generated from `prog_tests/tests.h`, applies command-line filters, manages top-level and subtest accounting, captures logs, optionally runs tests in parallel worker processes, and prints text or JSON summaries.

## Important APIs/data structures
The global `struct test_env env` stores filters, verbosity, worker state, current test/subtest pointers, saved stdout/stderr, network namespace state, watchdog timer state, and summary counters. `struct prog_test_def` records each generated test name, number, normal or serial function pointer, cgroup-cleanup flag, and traffic-monitor selection. Public test APIs exported through `test_progs.h` include `test__start_subtest_with_desc()`, `test__end_subtest()`, `test__skip()`, `test__fail()`, `test__join_cgroup()`, `bpf_find_map()`, `compare_map_keys()`, `compare_stack_ips()`, `netns_new()`, `netns_free()`, `start_libbpf_log_capture()`, `write_sysctl()`, and `hexdump()`.

## Control flow
`main()` installs crash handling, parses `argp` options, switches to a flavor subdirectory when the executable name includes a suffix, initializes libbpf strict mode and logging, registers a session key, probes CPU/JIT state, and conditionally loads `bpf_testmod.ko`. It initializes the `prog_test_defs[]` table, then either lists/counts tests, forks worker processes, or runs tests serially. `run_one_test()` captures output, starts the watchdog, creates a network namespace for `ns_` tests, invokes the test, finalizes any open subtest, restores stdout, affinity, netns, cgroups, and libbpf capture, then dumps logs. In parallel mode, the server launches dispatcher threads that send `MSG_DO_TEST` messages over UNIX `SOCK_SEQPACKET` socketpairs; workers execute `worker_main()` and stream result/log/subtest messages back.

## Dependencies
The file depends on `test_progs.h`, `testing_helpers.h`, `cgroup_helpers.h`, `network_helpers.h`, `json_writer.h`, `verification_cert.h`, libbpf, BTF APIs, POSIX signals/timers/pthreads, Linux keyctl, and generated `prog_tests/tests.h`. Traffic monitor support is compiled behind `TRAFFIC_MONITOR`.

## Integration points
It is the anchor for most `tools/testing/selftests/bpf/prog_tests` tests: those tests call assertion macros and lifecycle functions declared in `test_progs.h`. It integrates with `bpf_testmod.ko`, cgroup helpers, network namespace helpers, traffic monitoring, libbpf print callbacks, BTF tramp-link queries, and the selftest build's generated weak symbol table.

## Risks
Parallel execution relies on a custom message protocol and careful log chunking; protocol drift can corrupt summaries. Stdio hijacking is glibc-specific with no-op stubs for other libc implementations. Cleanup bugs can leave cgroups, namespaces, loaded modules, or worker processes behind. Watchdog termination uses SIGSEGV, so failures can look like crashes. Filters use glob-like matching implemented locally, not full shell glob semantics.

## Test/build signals
Successful build requires generated `prog_tests/tests.h`, libbpf, BTF support, and the BPF selftest object/module outputs. Runtime success is summarized as `Summary: ... PASSED, ... SKIPPED, ... FAILED`; exit code is failure when any selected test fails, `EXIT_NO_TEST` when none run, and infrastructure errors for setup failures. Options such as `--list`, `--count`, `--workers`, `--json-summary`, and `--watchdog-timeout` provide validation signals for selection, concurrency, and reporting.
