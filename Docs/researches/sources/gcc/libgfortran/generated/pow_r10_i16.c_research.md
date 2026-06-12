# Research: sources/gcc/libgfortran/generated/pow_r10_i16.c

## Purpose
Implements the libgfortran helper for `REAL(10) ** INTEGER(16)` using exponentiation by squaring. The file is generated and only participates in the build when `HAVE_GFC_REAL_10` and `HAVE_GFC_INTEGER_16` are available.

## Important APIs/Data Structures
The exported symbol is `GFC_REAL_10 pow_r10_i16 (GFC_REAL_10 a, GFC_INTEGER_16 b)`. Its local state is the accumulator `pow`, the running base `x`, the signed exponent copy `n`, and an unsigned work exponent `GFC_UINTEGER_16 u`.

## Control Flow
The function initializes `pow` to `1` and returns immediately for exponent zero. For negative exponents it flips the base with `x = pow / x`, converts the magnitude to `u`, and then runs a standard bit-test, shift, and square loop until `u` becomes zero.

## Dependencies
The code relies on `libgfortran.h` for kind typedefs and `export_proto`. Numeric behavior for division by zero, overflow, underflow, and NaN propagation is delegated to the floating-point environment rather than handled explicitly.

## Integration Points
This helper belongs to the generated `pow_r*_i*` family that compiler-lowered Fortran exponentiation can call for mixed real/integer kinds. Selection happens at compile time through the symbol name, not through a runtime dispatch table.

## Risks
`u = -n` is vulnerable when `b` is the most negative `INTEGER(16)` value, because negating that signed value can overflow before the unsigned assignment. Negative exponents also divide by the input base without guarding `a == 0`, so exceptional floating behavior is possible by design.

## Test/Build Signals
The file contains no assertions or dedicated tests. Build inclusion is entirely macro-gated, and validation is expected to come from broader libgfortran intrinsic and floating-kind test coverage.
