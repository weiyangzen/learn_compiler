# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/udivdi3_test.c

## Purpose
This file tests the unsigned 64-bit division builtin `__udivdi3`. It checks quotient results for a small set of simple and high-bit operands.

## Important APIs/Data Structures
The tested API is `COMPILER_RT_ABI du_int __udivdi3(du_int a, du_int b)`. The helper `test__udivdi3(du_int a, du_int b, du_int expected_q)` calls the builtin, compares the quotient to the expected value, and reports the operands, actual quotient, and expected quotient on mismatch. `du_int` and `COMPILER_RT_ABI` are from `int_lib.h`.

## Control Flow
`main` runs five direct cases: `0 / 1`, `2 / 1`, the high bit set divided by `1`, the high bit set divided by `2`, and all-ones divided by `2`. The test returns immediately on the first mismatch and does not test division by zero.

## Dependencies
The file includes `int_lib.h` and `<stdio.h>`. The builtin implementation is linked from `%librt`, and lit requires `librt_has_udivdi3`.

## Integration Points
This is part of compiler-rt's integer arithmetic builtin unit tests. It focuses on quotient-only division behavior and complements other division/modulo tests in the same directory.

## Risks
Coverage is intentionally narrow and does not check divisors other than `1` and `2`, odd divisors except through the dividend, remainder behavior, or division-by-zero handling. The diagnostic uses signed `%lld` formatting for unsigned values, which can display high-bit operands awkwardly even though comparison behavior is unaffected.

## Test/Build Signals
Passing execution exits `0`. Any quotient mismatch prints `error in __udivdi3: ...` and exits nonzero. The lit feature gate prevents running when the runtime lacks `__udivdi3`.
