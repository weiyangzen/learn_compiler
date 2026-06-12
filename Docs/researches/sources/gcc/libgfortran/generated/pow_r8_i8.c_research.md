# Research: sources/gcc/libgfortran/generated/pow_r8_i8.c

## Purpose
Implements the generated libgfortran helper for `REAL(8) ** INTEGER(8)`. It is only enabled when `HAVE_GFC_REAL_8` and `HAVE_GFC_INTEGER_8` are available for the target.

## Important APIs/Data Structures
The exported function is `GFC_REAL_8 pow_r8_i8 (GFC_REAL_8 a, GFC_INTEGER_8 b)`. Its working variables are a running result `pow`, the current base `x`, the signed exponent `n`, and the unsigned magnitude `GFC_UINTEGER_8 u`.

## Control Flow
The implementation initializes the result to the multiplicative identity and treats zero exponent as a fast return. For nonzero exponents it optionally converts to reciprocal-base form and then uses repeated low-bit tests, shifts, and squaring to accumulate the final power.

## Dependencies
`libgfortran.h` provides all required type aliases and `export_proto`. Numerical edge-case handling is intentionally deferred to the platform floating-point environment.

## Integration Points
This symbol belongs to the generated real/integer power helper matrix that the Fortran front end targets during lowering. The symbol name itself identifies the correct runtime routine for the operand kinds.

## Risks
The conversion of a negative exponent to an unsigned magnitude has the usual signed-minimum overflow edge case. The function also leaves zero-to-negative-power behavior, NaN propagation, and overflow management entirely to hardware semantics.

## Test/Build Signals
There is no file-local test harness or assertion coverage. Macro guards determine whether the helper is emitted, and correctness must be verified by the surrounding libgfortran test infrastructure.
