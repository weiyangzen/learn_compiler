# Research: sources/llvm-project/libc/fuzzing/math/log10_fuzz.cpp

## Purpose
Fuzzes LLVM libc `log10(double)` against MPFR.

## Important APIs/data structures
Uses `LIBC_NAMESPACE::log10`, MPFR `mpfr_t`, and double inputs.

## Control flow
The fuzzer skips NaN, infinity, negative values, and negative zero, computes `mpfr_log10`, converts to double, and traps on exact mismatch.

## Dependencies
Depends on `src/math/log10.h`, MPFR wrapper, math predicates, memcpy, and iostream.

## Integration points
Registered as `log10_fuzz` with MPFR support.

## Risks
Negative values are filtered, so NaN-producing domain behavior is not covered. Exact comparison catches last-bit differences.

## Test/build signals
Fuzzer runs validate accepted base-10 logarithm outputs against MPFR.
