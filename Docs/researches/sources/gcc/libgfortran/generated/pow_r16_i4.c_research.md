# Research: sources/gcc/libgfortran/generated/pow_r16_i4.c

## Purpose
Implements the generated libgfortran helper for `REAL(16) ** INTEGER(4)`. It exists only on targets that expose `HAVE_GFC_REAL_16` together with `HAVE_GFC_INTEGER_4`.

## Important APIs/Data Structures
The exported routine is `GFC_REAL_16 pow_r16_i4 (GFC_REAL_16 a, GFC_INTEGER_4 b)`. Local data is minimal: accumulator `pow`, mutable base `x`, signed exponent `n`, and unsigned magnitude `GFC_UINTEGER_4 u`.

## Control Flow
`pow` starts at `1`, so exponent zero falls through as the multiplicative identity. For negative exponents the code computes a reciprocal base, stores the exponent magnitude in `u`, and then executes the bit-driven multiply-and-square loop until every exponent bit is consumed.

## Dependencies
The implementation depends on `libgfortran.h` for kind typedefs and export declarations. It does not depend on any shared helper function beyond those macros and the platform floating-point semantics.

## Integration Points
This file participates in the generated helper family that backs kind-specific Fortran `**` lowering. Front-end kind resolution determines whether this exact symbol is referenced by compiled code.

## Risks
The code assumes `-n` is representable when converting a negative exponent to `u`, which is not true for the minimum `INTEGER(4)` value. It also performs no guard around `a == 0` for negative exponents and does nothing to suppress floating overflow or loss of precision.

## Test/Build Signals
There is no local instrumentation or unit test scaffolding. The macro guard decides whether the file contributes a symbol, and behavioral confidence depends on external libgfortran tests.
