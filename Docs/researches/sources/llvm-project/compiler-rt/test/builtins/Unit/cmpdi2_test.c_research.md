# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/cmpdi2_test.c

## Purpose
This test verifies `__cmpdi2`, compiler-rt's signed 64-bit comparison helper.

## Important APIs/Data Structures
It declares `COMPILER_RT_ABI si_int __cmpdi2(di_int a, di_int b)`. The expected return convention is encoded in comments: `0` for less-than, `1` for equal, and `2` for greater-than.

## Control Flow
`main()` tests equality cases, less-than cases, greater-than cases, and comparisons around high/low 32-bit component differences. `test__cmpdi2()` calls the helper, compares the result code, and prints a diagnostic on mismatch.

## Dependencies
Dependencies are `int_lib.h`, `<stdio.h>`, and lit feature `librt_has_cmpdi2`.

## Integration Points
The file links `%librt` and exercises the ABI helper used by compiler-generated signed 64-bit comparisons on targets that need library calls.

## Risks
The case set focuses on positive-looking hexadecimal patterns and does not deeply explore negative signed ordering beyond all-ones equality. It relies on compiler-rt typedef widths verified by a compile-time assertion.

## Test/Build Signals
The lit run succeeds with exit `0`; mismatches print both operands, actual comparison code, and expected code.
