# Research: sources/gcc/libgfortran/generated/pow_r16_i16.c

## Purpose
Implements the libgfortran helper for `REAL(16) ** INTEGER(16)`. The source is generated and enabled only when both `HAVE_GFC_REAL_16` and `HAVE_GFC_INTEGER_16` are defined.

## Important APIs/Data Structures
The public entry point is `GFC_REAL_16 pow_r16_i16 (GFC_REAL_16 a, GFC_INTEGER_16 b)`. Its working state consists of `pow`, `x`, signed exponent `n`, and unsigned exponent magnitude `GFC_UINTEGER_16 u`.

## Control Flow
The function uses the standard binary method: initialize the result to `1`, detect negative exponents to invert the base, then repeatedly multiply the accumulator when the low bit of `u` is set and square `x` after each shift. A zero exponent skips the loop and leaves the result at `1`.

## Dependencies
Only `libgfortran.h` is included, providing type aliases and `export_proto`. The routine assumes the platform's `REAL(16)` support behaves according to the target floating-point ABI for exceptional values.

## Integration Points
The symbol is one generated member of the `pow_r*_i*` intrinsic-helper set used by Fortran code generation. It is linked directly when the front end resolves a `REAL(16)` base and `INTEGER(16)` exponent combination.

## Risks
Negating the most negative `INTEGER(16)` exponent before conversion to unsigned is a latent overflow hazard in C. Large positive exponents, division by zero for negative exponents, and nonfinite propagation are all left to hardware behavior rather than guarded by runtime checks.

## Test/Build Signals
The file has no embedded tests, asserts, or bounds checks. Support is entirely controlled by feature macros, so target coverage depends on libgfortran's broader kind-specific intrinsic tests.
