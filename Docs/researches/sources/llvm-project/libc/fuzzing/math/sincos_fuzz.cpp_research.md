# Research: sources/llvm-project/libc/fuzzing/math/sincos_fuzz.cpp

## Purpose
Fuzzes LLVM libc `sincos(double, double *, double *)` against MPFR's combined sine/cosine reference.

## Important APIs/data structures
Uses `LIBC_NAMESPACE::sincos`, MPFR variables for input, sine output, and cosine output, and double input values.

## Control flow
The fuzzer skips NaN, infinity, and negative zero, computes `mpfr_sin_cos`, subnormalizes both outputs, calls LLVM libc `sincos`, and traps if either sine or cosine result differs.

## Dependencies
Depends on `src/math/sincos.h`, MPFR wrapper, math predicates, memcpy, and iostream.

## Integration points
Registered as `sincos_fuzz` with MPFR support.

## Risks
The same MPFR ternary output status is used to subnormalize both sine and cosine results. Exact equality requires both outputs to be correctly rounded.

## Test/build signals
Fuzzer runs validate both `sincos` outputs for each accepted input.
