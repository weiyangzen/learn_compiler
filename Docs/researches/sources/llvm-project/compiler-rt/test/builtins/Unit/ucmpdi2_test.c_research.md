# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/ucmpdi2_test.c

## Purpose
This file tests the unsigned 64-bit comparison builtin `__ucmpdi2`. The expected return convention is `0` for less-than, `1` for equality, and `2` for greater-than.

## Important APIs/Data Structures
The tested API is `COMPILER_RT_ABI si_int __ucmpdi2(du_int a, du_int b)`. The helper `test__ucmpdi2(du_int a, du_int b, si_int expected)` invokes the builtin and reports mismatches with both operands in hexadecimal. `du_int` and `si_int` come from `int_lib.h`.

## Control Flow
`main` first verifies equality for zero, small values, 32-bit boundary values, a value crossing into the high 32-bit word, and all-ones. It then compares a fixed 64-bit value against larger high-word operands, smaller high-word operands, and neighbors with the same high word but different low word. Each failure exits immediately.

## Dependencies
The file includes `int_lib.h` and `<stdio.h>`. Runtime linkage comes from `%librt`, and lit requires `librt_has_ucmpdi2`.

## Integration Points
This test is part of compiler-rt's integer comparison builtin coverage. It pairs with `ucmpti2_test.c`, which extends the same return convention to unsigned 128-bit integers.

## Risks
The test uses literal constants that exercise high/low word ordering, but it is still a hand-picked table rather than exhaustive coverage. Some `printf` format specifiers use `long long` assumptions for `du_int`; this is consistent with typical compiler-rt typedefs but is part of the ABI expectation.

## Test/Build Signals
Passing execution returns `0`. A mismatch prints `error in __ucmpdi2(...)` with actual and expected comparison code, then returns nonzero.
