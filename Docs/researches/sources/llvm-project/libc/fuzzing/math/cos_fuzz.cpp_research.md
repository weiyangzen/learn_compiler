# Research: sources/llvm-project/libc/fuzzing/math/cos_fuzz.cpp

## Purpose
Fuzzes LLVM libc `cos(double)` against MPFR.

## Important APIs/data structures
Uses `LIBC_NAMESPACE::cos`, MPFR `mpfr_t`, and double inputs.

## Control flow
The fuzzer skips NaN, infinity, and negative zero, computes the rounded MPFR cosine, and traps if LLVM libc returns a different double.

## Dependencies
Depends on `src/math/cos.h`, MPFR wrapper, standard math predicates, memcpy, and iostream diagnostics.

## Integration points
Registered as `cos_fuzz` with MPFR support in math fuzzing CMake.

## Risks
Trigonometric argument reduction differences can trigger exact-comparison failures. Special values are filtered rather than checked here.

## Test/build signals
`cos_fuzz` should build with MPFR and trap on any accepted finite input producing a nonmatching result.
