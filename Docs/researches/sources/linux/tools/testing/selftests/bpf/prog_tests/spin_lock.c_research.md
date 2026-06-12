# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/spin_lock.c

## Purpose
This file tests BPF spin-lock correctness in both accepted and rejected programs. It stresses successful lock usage under concurrent `bpf_prog_test_run_opts()` calls and verifies precise verifier rejection messages for invalid lock identity and lock-held call patterns.

## Important APIs/data structures
Important data are `spin_lock_fail_tests[]`, which maps BPF program names to expected verifier log regexes, and the global verifier `log_buf`. The test uses generated `test_spin_lock` and `test_spin_lock_fail` skeletons, `bpf_object_open_opts` kernel log capture, `bpf_object__find_program_by_name`, `bpf_program__set_autoload`, `bpf_prog_test_run_opts`, POSIX regex, and pthreads.

## Control flow
`test_spin_lock()` first calls `test_spin_lock_success()`, which loads the success skeleton and starts four threads repeatedly running the same BPF program against `pkt_v4`. It then iterates failure cases as subtests. Each failure subtest opens the failure skeleton with verifier logging, enables one program, expects load failure, optionally skips unsupported JIT/kfunc cases, and regex-matches the expected verifier diagnostic.

## Dependencies
Dependencies include libbpf skeletons, regex support, pthreads, packet fixtures from `network_helpers.h`, and kernel verifier messages for spin-lock misuse.

## Integration points
The success path integrates with BPF program test-run infrastructure, while failure cases integrate directly with verifier log output. This makes the file both a functional test and a verifier diagnostics regression test.

## Risks
Verifier log strings and register formatting can change, making regexes brittle. Concurrent test runs assume no hidden shared-state races in the BPF program. JIT kfunc support differences can trigger skips.

## Test/build signals
Passing signals are all worker threads returning successful test-run results, expected failure skeleton load errors, matching verifier messages for every enabled invalid program, and no unexpected success from lock-misuse programs.
