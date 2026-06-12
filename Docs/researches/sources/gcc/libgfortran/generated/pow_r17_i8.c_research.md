# Research: sources/gcc/libgfortran/generated/pow_r17_i8.c

## Purpose
Implements the generated libgfortran helper for `REAL(17) ** INTEGER(8)`. It only contributes code when `HAVE_GFC_REAL_17` and `HAVE_GFC_INTEGER_8` are both enabled.

## Important APIs/Data Structures
The exported function is `GFC_REAL_17 pow_r17_i8 (GFC_REAL_17 a, GFC_INTEGER_8 b)`. Its state is limited to `pow`, `x`, the signed exponent `n`, and the unsigned work exponent `GFC_UINTEGER_8 u`.

## Control Flow
The function seeds the result with `1`, handles zero exponent as a no-op, and uses reciprocal-base setup for negative exponents. It then runs the usual exponentiation-by-squaring loop that multiplies on odd bits and squares between right shifts.

## Dependencies
The file depends on `libgfortran.h` for type aliases and symbol export support. Floating-point corner cases are intentionally delegated to the target ABI rather than normalized inside the helper.

## Integration Points
This symbol is part of the generated libgfortran surface area that supports kind-specific lowering of the Fortran `**` operator. Call sites bind directly to `pow_r17_i8` when the front end selects this combination.

## Risks
The same signed-minimum negation issue applies to `INTEGER(8)` exponents. There is also no special handling for negative exponents combined with a zero base, and very large exponents can amplify floating overflow or underflow.

## Test/Build Signals
The translation unit carries no local tests or diagnostics. Feature macros control whether it is built, and verification must come from the larger libgfortran intrinsic regression suite.
