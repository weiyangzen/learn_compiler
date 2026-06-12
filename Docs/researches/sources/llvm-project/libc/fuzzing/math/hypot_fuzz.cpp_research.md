# Research: sources/llvm-project/libc/fuzzing/math/hypot_fuzz.cpp

## Purpose
Fuzzes LLVM libc `hypot(double, double)` against MPFR.

## Important APIs/data structures
Uses `LIBC_NAMESPACE::hypot`, three MPFR variables for x, y, and output, and pairs of double inputs.

## Control flow
The fuzzer reads double pairs, returns early if either is NaN, infinity, or negative zero, computes `mpfr_hypot`, converts to double, and traps on mismatch.

## Dependencies
Depends on `src/math/hypot.h`, MPFR wrapper, math predicates, memcpy, and iostream.

## Integration points
Registered as `hypot_fuzz` with `NEED_MPFR`.

## Risks
Unlike many sibling fuzzers, invalid input returns from the whole fuzzer instead of continuing, which can reduce coverage after the first invalid pair. Exact comparison is strict for overflow/underflow behavior.

## Test/build signals
Running the fuzzer validates finite non-negative-zero input pairs against MPFR.
