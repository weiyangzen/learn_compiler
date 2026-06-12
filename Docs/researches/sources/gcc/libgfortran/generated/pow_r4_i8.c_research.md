# Research: sources/gcc/libgfortran/generated/pow_r4_i8.c

## Purpose
Implements the generated libgfortran helper for `REAL(4) ** INTEGER(8)`. The file is only compiled when `HAVE_GFC_REAL_4` and `HAVE_GFC_INTEGER_8` are both supported.

## Important APIs/Data Structures
The entry point is `GFC_REAL_4 pow_r4_i8 (GFC_REAL_4 a, GFC_INTEGER_8 b)`. Its local variables are the result accumulator `pow`, the mutable base `x`, the signed exponent `n`, and the unsigned magnitude variable `GFC_UINTEGER_8 u`.

## Control Flow
The function initializes `pow = 1` and exits early for zero exponent. Negative exponents invert the base and convert the exponent magnitude to `u`, after which a compact exponentiation-by-squaring loop processes one bit of `u` per iteration.

## Dependencies
The implementation uses only definitions from `libgfortran.h`. Floating behavior such as divide-by-zero, infinities, NaNs, and precision loss is not mediated by the helper itself.

## Integration Points
This helper is one kind-specific endpoint in libgfortran's generated power runtime. Compiler-lowered code references it directly when a `REAL(4)` base and `INTEGER(8)` exponent require a library call.

## Risks
The `u = -n` conversion is still exposed to the signed-minimum corner case for the exponent type. Because `REAL(4)` has the narrowest precision in this set, repeated squaring can overflow or lose significance quickly.

## Test/Build Signals
No built-in tests, assertions, or diagnostics are present. Macro guards decide whether the helper is compiled, and validation is expected elsewhere in libgfortran.
