# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/timer_lockup.c

## Purpose
This file stress-tests a BPF timer lockup/deadlock race by running two timer programs concurrently on separate CPUs and validating expected error outcomes.

## Important APIs/data structures
The entry point is `test_timer_lockup()`. `timer_lockup_thread()` repeatedly calls `bpf_prog_test_run_opts()` with `pkt_v4`. Shared globals point at skeleton BSS fields `timer1_err` and `timer2_err`, while `cpu` assigns affinities and `skip` records unreproduced races.

## Control flow
The test skips on systems with fewer than two CPUs. It opens and loads `timer_lockup`, grabs FDs for `timer1_prog` and `timer2_prog`, and creates two pthreads. Each thread pins itself to a different CPU, repeatedly runs its program until either BSS error field changes, or after enough iterations marks the test skipped. After joins, the test accepts `0` or `-EDEADLK` for each timer error field.

## Dependencies
Dependencies include `timer_lockup.skel.h`, pthread affinity APIs, `network_helpers.h` for `pkt_v4`, `sysinfo` CPU count, and BPF timer support.

## Integration points
The selftest runner invokes `test_timer_lockup()`. The userspace file integrates with BPF-side race detection through shared BSS error fields.

## Risks
The race may not reproduce on a given run, producing a skip. Affinity setting can fail in constrained environments. Global state is not reset between repeated invocations in the same process except through skeleton BSS setup and initial globals, so this test is best treated as a normal one-shot selftest.

## Test/build signals
Passing signals are successful skeleton load, thread creation/join, and final BSS errors equal to `0` or `-EDEADLK`. Systems without enough CPUs, unsupported timer features, or unreproduced races produce skips.
