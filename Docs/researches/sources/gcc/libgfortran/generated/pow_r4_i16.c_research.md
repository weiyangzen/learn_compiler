# Research: sources/gcc/libgfortran/generated/pow_r4_i16.c

## Purpose
Implements the generated libgfortran helper for `REAL(4) ** INTEGER(16)`. It is present only when `HAVE_GFC_REAL_4` and `HAVE_GFC_INTEGER_16` are defined.

## Important APIs/Data Structures
The exported symbol is `GFC_REAL_4 pow_r4_i16 (GFC_REAL_4 a, GFC_INTEGER_16 b)`. Local storage is the accumulator `pow`, the active base `x`, the signed exponent `n`, and an unsigned magnitude `GFC_UINTEGER_16 u`.

## Control Flow
The routine returns `1` for exponent zero by leaving the accumulator unchanged. Nonzero exponents use reciprocal-base conversion for negative values and then run a binary exponentiation loop that shifts `u`, conditionally multiplies `pow`, and squares `x`.

## Dependencies
The helper only includes `libgfortran.h`, which provides the kind names and export machinery. Floating-point exceptions and rounding behavior are left to the platform's `REAL(4)` implementation.

## Integration Points
This function is part of the generated interface used by compiler-lowered Fortran exponentiation for a `REAL(4)` base and `INTEGER(16)` exponent. The front end chooses the symbol directly from operand kinds.

## Risks
Negating the most negative `INTEGER(16)` exponent is a potential undefined overflow before conversion to `GFC_UINTEGER_16`. Small `REAL(4)` precision also makes overflow, underflow, and accumulated rounding error more visible for large exponents.

## Test/Build Signals
The file has no local test scaffolding or assertions. Build inclusion is feature-macro driven, so runtime assurance depends on the external libgfortran test suite.
