# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/kernel_flag.c

## Purpose
Tests kernel-originated BPF invocation gating by using an LSM skeleton to permit normal skeleton loading while blocking light-skeleton loading.

## Important APIs/Data Structures
Uses `test_kernel_flag.skel.h`, `kfunc_call_test.skel.h`, `kfunc_call_test.lskel.h`, BSS `monitored_tid`, `sys_gettid()`, and skeleton open/load helpers.

## Control Flow
The test loads and attaches the LSM skeleton for the current thread, loads the normal kfunc call skeleton and expects success, then attempts to load the light skeleton and expects failure due to blocked kernel-based `bpf()` invocations. Cleanup resets `monitored_tid`.

## Dependencies
Requires BPF LSM support, kfunc call skeletons, and light skeleton behavior that performs kernel-side BPF syscalls subject to the gatekeeper.

## Integration Points
Connects LSM BPF policy with libbpf skeleton and light-skeleton loading paths.

## Risks
If LSM attach fails the rest of the test is skipped. The expected lskel failure is tightly coupled to how light skeletons issue BPF operations.

## Test/Build Signals
Passing signals are successful LSM load/attach, successful normal skeleton load, and expected error pointer for light skeleton open/load.
