# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_div0.c

## Purpose
This file verifies division and modulo behavior when the divisor may be zero. It checks both socket and tc program contexts for 32-bit and 64-bit ALU operations and expected runtime-style results after verifier zero-divisor handling.

## Important APIs/Data Structures
The file is a collection of naked programs using BPF ALU division and modulo instructions. It uses socket and tc sections and `__success_unpriv` for the simpler socket cases.

## Control Flow
Programs set up divisors that are zero, conditionally zero, or guarded by comparisons, then execute `DIV` or `MOD` operations. They return constants or computed results that encode the expected BPF semantics for zero division and zero modulo handling.

## Dependencies
It depends on BPF instruction semantics, verifier scalar tracking for zero checks, and `bpf_misc.h` annotations. No external maps or helpers are used.

## Integration Points
The selftest harness validates successful load and exact return values. The two program types ensure both classic socket-filter style and classifier style generated instructions follow the same verifier and JIT expectations.

## Risks
ALU zero-divisor semantics are architecture-sensitive when JITed, so verifier/JIT consistency is the main risk. Any change to defined modulo-by-zero result behavior would require updating expected return values.

## Test/Build Signals
Every program is expected to load successfully. Return values such as 42, 8, 0, 1, 2, and -1 are the observable signals that the division/modulo corner cases are handled consistently.
