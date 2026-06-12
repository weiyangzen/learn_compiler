# Research: sources/linux/tools/testing/selftests/bpf/progs/atomic_bounds.c

## Purpose
Tests whether the verifier can reason about the return value of an atomic add on a local stack variable and avoid treating an impossible loop as reachable.

## Important APIs/Data Structures
Uses `skip_tests`, fentry section `fentry/bpf_fentry_test1`, `BPF_PROG(sub, int x)`, and `__sync_fetch_and_add`.

## Control Flow
When atomics tests are enabled, the program initializes `a` to zero, stores the old value from atomic add in `b`, and enters `while (b)` only if the verifier/runtime believes `b` may be nonzero. Since `b` is certainly zero, the program should load.

## Dependencies
Depends on `linux/bpf.h`, BPF helper/tracing headers, `stdbool.h`, and `ENABLE_ATOMICS_TESTS`.

## Integration Points
Integrates atomic return-value precision with verifier bounds/control-flow reasoning.

## Risks
If atomics support is disabled, userspace should honor `skip_tests`. If verifier precision regresses, the loop may be rejected or treated incorrectly.

## Test/Build Signals
Success is `skip_tests == false` on supported builds and successful fentry program load without verifier complaints about the loop.
