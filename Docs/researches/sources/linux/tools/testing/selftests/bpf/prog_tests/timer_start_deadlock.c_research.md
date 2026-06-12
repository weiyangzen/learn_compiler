# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/timer_start_deadlock.c

## Purpose
This file is a regression test for a deadlock scenario involving `bpf_timer_start()` from a syscall-triggered BPF program and a tracepoint callback path.

## Important APIs/data structures
The sole entry point is `test_timer_start_deadlock()`. It uses `timer_start_deadlock.skel.h`, `bpf_prog_test_run_opts()`, the `start_timer` BPF program, and the BSS field `tp_called`.

## Control flow
The test opens/loads and attaches the skeleton, obtains the FD for `start_timer`, then runs it with `bpf_prog_test_run_opts()`. The key behavioral assertion is that the call returns instead of deadlocking. It then checks the test-run return value and verifies `tp_called == 1`, showing the tracepoint path ran.

## Dependencies
Dependencies are `test_progs.h`, generated skeleton support, BPF timers, BPF program test-run support, and the tracepoint/syscall behavior encoded in the BPF-side program.

## Integration points
The selftest runner calls `test_timer_start_deadlock()`. Userspace provides only orchestration and BSS validation; the actual deadlock trigger lives in the generated skeleton's BPF object.

## Risks
If the kernel regresses, the test can hang rather than fail with an assertion. There is no explicit timeout in this file, so outer selftest infrastructure must enforce runtime bounds.

## Test/build signals
Build requires `timer_start_deadlock.skel.h`. Runtime pass means skeleton load/attach succeeds, `bpf_prog_test_run_opts()` returns success with retval zero, and `tp_called` equals one.
