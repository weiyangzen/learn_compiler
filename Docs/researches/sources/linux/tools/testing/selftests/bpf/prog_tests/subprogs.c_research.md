# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/subprogs.c

## Purpose
This file tests BPF subprogram loading, execution results, unused subprogram handling, and robustness while `/proc/sys/net/core/bpf_jit_harden` is toggled concurrently.

## Important APIs/data structures
It defines `struct toggler_ctx` for the JIT hardening toggler thread. The file uses generated `test_subprogs` and `test_subprogs_unused` skeletons, `pthread_create`, `open`, `lseek`, `write`, skeleton attach/destroy APIs, and BSS results `res1` through `res4`.

## Control flow
`test_subprogs_alone()` loads and attaches the main skeleton, triggers it with `usleep(1)`, checks expected BSS results, then ensures the unused-subprogram skeleton can load. `test_subprogs_with_jit_harden_toggling()` opens the JIT hardening sysctl, starts a thread alternating values `2` and `0`, repeatedly opens and loads the skeleton, stops the thread, and closes the sysctl. `test_subprogs()` runs both subtests.

## Dependencies
Dependencies include writable access to the JIT hardening sysctl for the stress subtest, generated skeletons, pthreads, and a BPF attach point triggered during sleep.

## Integration points
The test integrates libbpf subprogram relocation/loading with kernel JIT hardening configuration. It validates both runtime subprogram calls and load-time resilience under configuration churn.

## Risks
The JIT hardening subtest needs permissions to write the sysctl and can fail or skip depending on environment policy. Timing of the toggler thread is intentionally racy. Expected BSS values depend on companion BPF arithmetic.

## Test/build signals
Passing signals are BSS values `12`, `17`, `19`, and `36`, successful load of unused subprogram object, and repeated skeleton loads while JIT hardening toggles.
