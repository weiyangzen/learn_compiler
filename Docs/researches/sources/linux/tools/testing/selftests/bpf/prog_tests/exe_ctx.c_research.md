# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/exe_ctx.c

## Purpose
Tests BPF execution context tracking around syscalls through the `test_ctx` skeleton.

## Important APIs/data structures
Uses `test_ctx` skeleton, `syscall`, and test harness assertions over BPF-side context data.

## Control flow
The test loads and attaches the skeleton, triggers a syscall path, and validates that BPF programs recorded the expected execution context before destroying the skeleton.

## Dependencies
Requires generated skeleton, syscall trace/attach support, and the kernel execution-context feature being tested.

## Integration points
Connects syscall execution with BPF-side context observation.

## Risks
Thin userspace wrapper means most details must be debugged in the BPF source and verifier logs.

## Test/build signals
Success is clean skeleton load/attach and expected BSS or data values after the syscall trigger.
