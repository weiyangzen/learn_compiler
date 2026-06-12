# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/powisf2_test.c

## Purpose
This file tests `__powisf2`, the compiler-rt ABI helper for raising a `float` base to an `int` exponent. Its main purpose is to ensure the single-precision implementation matches expected IEEE behavior for zero, negative zero, infinities, exponent extremes, and representative finite powers.

## Important APIs/Data Structures
- `COMPILER_RT_ABI float __powisf2(float a, int b)`: external builtin under test.
- `test__powisf2(float a, int b, float expected)`: helper that calls the builtin and checks both equality and sign bit equality.
- `INFINITY`, `signbit`, `INT_MAX`, and `INT_MIN` drive the edge-case matrix.

## Control Flow
The test runs as an early-exit sequence in `main`. It starts with all tested bases raised to exponent zero, then tests positive exponents against positive zero, negative zero, `1`, positive infinity, and negative infinity. It then repeats the same classes for negative exponents, checking reciprocal behavior and signed-zero results. Final finite cases cover `2` and `-2` with exponents `10`, `19`, and `31`, including negative exponents.

## Dependencies
- Lit builds and runs with `%clang_builtins %s %librt -o %t && %run %t`.
- `REQUIRES: librt_has_powisf2` restricts execution to runtimes that provide this builtin.
- `int_lib.h` supplies compiler-rt ABI definitions and test-environment integer definitions.
- `<math.h>` and `<stdio.h>` provide floating constants/sign checks and diagnostics.

## Integration Points
The file is the single-precision counterpart to the other `powi` tests in this directory. It is intended to catch regressions in the compiler-rt runtime entry point that Clang can emit for `float` integer-power operations.

## Risks
- Floating literals such as `2147483648.` are written as double constants before conversion to `float`; the selected values remain representable enough for the intended exact comparisons.
- Signed-zero behavior is central; library implementations that compute the right magnitude but lose sign will fail.
- The `INT_MIN` cases are important because exponent-negation shortcuts can overflow.

## Test/Build Signals
Passing behavior is a zero process exit after all cases run. A failure prints `error in __powisf2(...)` with the input, computed result, and expected result.
