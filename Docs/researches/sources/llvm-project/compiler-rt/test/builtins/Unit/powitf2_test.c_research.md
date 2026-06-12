# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/powitf2_test.c

## Purpose
This file tests `__powitf2`, the integer-power builtin for `long double` when `long double` has a 113-bit mantissa, meaning IEEE binary128/quad precision. It ensures quad-precision power-by-integer behavior matches the same edge-case expectations as the narrower `powi` variants.

## Important APIs/Data Structures
- `COMPILER_RT_ABI long double __powitf2(long double a, int b)`: external builtin under test.
- `test__powitf2(long double a, int b, long double expected)`: helper that compares value equality and sign-bit equality.
- `__LDBL_MANT_DIG__ == 113`: compile-time guard that determines whether the substantive test code is built and run.
- `INFINITY`, `signbit`, `INT_MAX`, and `INT_MIN` cover the boundary inputs.

## Control Flow
The helper and builtin declaration are compiled only for 113-bit-mantissa `long double`. `main` uses the same guard: if supported, it performs a linear set of early-return checks for exponent zero, positive exponents, negative exponents, signed zero, infinities, and finite powers of `2` and `-2`; otherwise it prints `skipped` and exits successfully.

## Dependencies
- The lit build links `%librt` and requires `librt_has_powitf2`.
- `int_lib.h` is included only inside the binary128 guard, along with `<math.h>`.
- `<stdio.h>` is included unconditionally so the skip path can print a message.

## Integration Points
This test connects the compiler-rt runtime's quad-precision `powi` entry point to the lit unit-test suite. It also documents the expected platform contract: the test is meaningful only on targets where `long double` maps to a 113-bit format.

## Risks
- The source can pass by skipping on targets without 113-bit `long double`, so coverage depends on running the suite on a compatible target.
- As with the other `powi` tests, exact comparisons are deliberately narrow and would not generalize to arbitrary non-exact powers.
- Sign preservation for negative zero and negative infinity is a high-risk behavior because magnitude-only checks would not detect it.

## Test/Build Signals
On supported targets, success is a zero exit code after all cases complete. On unsupported `long double` formats, the expected visible signal is `skipped` plus a zero exit code.
