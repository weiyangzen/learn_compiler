# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/fexit_sleep.c

## Purpose
Tests sleepable fexit program attachment and execution timing.

## Important APIs/data structures
Uses generated fexit sleep skeletons, scheduler/time headers, and BPF-side counters for sleepable tracing programs.

## Control flow
The test loads and attaches sleepable fexit programs, triggers the target function, waits as needed, and verifies that the sleepable program ran with expected side effects.

## Dependencies
Requires sleepable tracing support, BTF target availability, and generated skeletons.

## Integration points
Connects fexit trampoline attachment with sleepable BPF execution context rules.

## Risks
Timing-sensitive checks can be affected by scheduler delays.

## Test/build signals
Success is clean load/attach and expected BPF-side completion for the sleepable fexit path.
