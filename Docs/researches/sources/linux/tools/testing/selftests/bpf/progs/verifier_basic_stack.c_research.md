# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_basic_stack.c

## Purpose
This file tests foundational stack verifier behavior: stack bounds, uninitialized reads, frame-pointer arithmetic, and alignment.

## Important APIs and Data Structures
It contains naked socket programs including `stack_out_of_bounds`, `uninitialized_stack1`, `uninitialized_stack2`, `invalid_fp_arithmetic`, `non_invalid_fp_arithmetic`, and `misaligned_read_from_stack`. Annotations distinguish privileged and unprivileged outcomes.

## Control Flow
Inline assembly performs controlled stack stores, loads, and pointer arithmetic. Some programs intentionally access beyond the stack frame or read uninitialized slots; one verifies that a benign frame-pointer pattern is accepted.

## Dependencies
The source depends on socket program verification, inline BPF assembly, and `bpf_misc.h` annotations.

## Integration Points
The verifier selftest runner loads each program and compares success/failure, unprivileged behavior, return values, and log messages.

## Risks
Stack-state tracking and unprivileged restrictions are precise verifier contracts. Small instruction changes can alter classification or stack depth messages.

## Test/Build Signals
Expected signals include rejection for out-of-bounds, invalid arithmetic, and misaligned access; success for initialized or verifier-approved stack patterns.
