# Research: sources/gcc/libgfortran/generated/pow_r16_i8.c

## Purpose
Implements the generated libgfortran helper for `REAL(16) ** INTEGER(8)`. The translation unit is active only when `HAVE_GFC_REAL_16` and `HAVE_GFC_INTEGER_8` are enabled by the target configuration.

## Important APIs/Data Structures
The entry point is `GFC_REAL_16 pow_r16_i8 (GFC_REAL_16 a, GFC_INTEGER_8 b)`. The function tracks the accumulator `pow`, the evolving base `x`, the signed exponent `n`, and the unsigned exponent-magnitude variable `GFC_UINTEGER_8 u`.

## Control Flow
The code uses exponentiation by squaring with early handling for zero exponent. Negative exponents are converted into reciprocal-base form, then the loop repeatedly multiplies the accumulator when `u & 1` and squares the base after each right shift until `u` becomes zero.

## Dependencies
`libgfortran.h` supplies the kind types and export macro. The helper otherwise has no internal libgfortran dependencies and relies on the floating-point runtime for exceptional cases.

## Integration Points
This symbol is part of the generated mixed real/integer power family used by the Fortran front end when it decides a runtime call is needed. The type-coded name is the contract between code generation and libgfortran.

## Risks
The `u = -n` step has a signed-minimum overflow corner case for `INTEGER(8)` exponents. Because reciprocal formation happens before any safety checks, negative powers of zero can raise floating exceptions or produce infinities/NaNs without an explicit libgfortran diagnostic.

## Test/Build Signals
The file contains no tests or assertions of its own. Build inclusion is feature-macro controlled, and correctness must be inferred from the surrounding runtime test infrastructure.
