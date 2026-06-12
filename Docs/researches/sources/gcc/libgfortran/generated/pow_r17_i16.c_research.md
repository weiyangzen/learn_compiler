# Research: sources/gcc/libgfortran/generated/pow_r17_i16.c

## Purpose
Implements the generated libgfortran helper for `REAL(17) ** INTEGER(16)`. It is only compiled on configurations that advertise `HAVE_GFC_REAL_17` and `HAVE_GFC_INTEGER_16`.

## Important APIs/Data Structures
The file exports `GFC_REAL_17 pow_r17_i16 (GFC_REAL_17 a, GFC_INTEGER_16 b)`. The implementation uses `pow`, `x`, `n`, and `GFC_UINTEGER_16 u` as its full working set.

## Control Flow
The algorithm is the same binary exponentiation pattern used across the family: initialize the result to `1`, invert the base for negative exponents, and then consume the exponent bits using repeated multiply and square operations. If `b` is zero, the loop never executes and the identity result is returned.

## Dependencies
The only direct dependency is `libgfortran.h`, which provides the kind aliases and the `export_proto` declaration mechanism. Runtime semantics for overflow, underflow, and nonfinite values come from the platform `REAL(17)` implementation.

## Integration Points
This helper is bound into compiler-generated Fortran exponentiation when the operand kinds resolve to `REAL(17)` and `INTEGER(16)`. No runtime type inspection occurs; linkage is entirely by symbol name.

## Risks
As in the other signed-exponent helpers, negating the smallest negative exponent is a potential C overflow before assignment to the unsigned variable. The function also trusts hardware floating semantics for problematic inputs such as zero raised to a negative power.

## Test/Build Signals
There are no local test cases or debug checks in the file. The compile guard determines whether the helper exists on a target, and validation must come from external libgfortran tests for that floating kind.
