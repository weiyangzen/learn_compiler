# Research: sources/llvm-project/libc/fuzzing/math/sin_fuzz.cpp

## Purpose
Fuzzes LLVM libc `sin(double)` against MPFR.

## Important APIs/data structures
Uses `LIBC_NAMESPACE::sin`, MPFR `mpfr_t`, and double inputs.

## Control flow
The harness skips NaN, infinity, and negative zero, computes MPFR sine with nearest rounding, converts to double, and traps on exact mismatch.

## Dependencies
Depends on `src/math/sin.h`, MPFR wrapper, math predicates, memcpy, and iostream diagnostics.

## Integration points
Registered as `sin_fuzz` with `NEED_MPFR`.

## Risks
Argument reduction and exact rounding are difficult for large finite values, making strict MPFR comparison valuable but potentially expensive.

## Test/build signals
Running `sin_fuzz` validates accepted finite inputs against MPFR.
