# Research: sources/llvm-project/libc/fuzzing/math/tan_fuzz.cpp

## Purpose
Fuzzes LLVM libc `tan(double)` against MPFR.

## Important APIs/data structures
Uses `LIBC_NAMESPACE::tan`, MPFR `mpfr_t`, and double inputs.

## Control flow
The fuzzer skips NaN, infinity, and negative zero, computes `mpfr_tan`, converts to double, and traps if LLVM libc differs.

## Dependencies
Depends on `src/math/tan.h`, MPFR wrapper, math predicates, memcpy, and iostream diagnostics.

## Integration points
Registered as `tan_fuzz` with MPFR support.

## Risks
Tangent is sensitive near poles and for large arguments; exact MPFR comparison can expose argument-reduction errors. Special cases are skipped.

## Test/build signals
Running `tan_fuzz` validates finite accepted tangent results against MPFR.
