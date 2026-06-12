# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_div_overflow.c

## Purpose
This file tests signed division and modulo overflow behavior around minimum integer values and -1 divisors. It covers 32-bit and 64-bit `DIV` and `MOD` overflow scenarios.

## Important APIs/Data Structures
The programs are naked tc programs using limits from `<limits.h>` and BPF ALU instructions. `_INT_MIN` is used as an expected return constant for modulo checks.

## Control Flow
Each program initializes a dividend/divisor pair that could overflow under signed arithmetic, performs the operation, and returns a value that confirms BPF-defined behavior. The verifier accepts these cases instead of rejecting them.

## Dependencies
It depends on BPF ALU semantics, tc program loading, and `bpf_misc.h` annotations. It also depends on verifier and JIT agreement for overflow corner cases.

## Integration Points
The harness checks `__success` and exact return values. These tests sit near the boundary between verifier acceptance and JIT code generation correctness.

## Risks
Architecture JITs can mishandle signed overflow if not carefully normalized. Changes in BPF signed division semantics would directly affect expected return values.

## Test/Build Signals
All eight programs should load successfully. Expected returns include zero for division overflow checks, `_INT_MIN` for 32-bit modulo cases, and one for 64-bit modulo cases.
