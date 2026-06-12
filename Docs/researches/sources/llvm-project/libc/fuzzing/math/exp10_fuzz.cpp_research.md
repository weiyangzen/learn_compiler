# Research: sources/llvm-project/libc/fuzzing/math/exp10_fuzz.cpp

## Purpose
Fuzzes LLVM libc `exp10(double)` against MPFR.

## Important APIs/data structures
Uses `LIBC_NAMESPACE::exp10`, MPFR `mpfr_t`, and double inputs from the fuzzer buffer.

## Control flow
For each finite non-negative-zero input, the fuzzer computes `mpfr_exp10`, subnormalizes, converts to double, and traps on exact mismatch.

## Dependencies
Depends on `src/math/exp10.h`, MPFR wrapper, math predicates, memcpy, and iostream diagnostics.

## Integration points
Registered as `exp10_fuzz` with `NEED_MPFR`.

## Risks
Large inputs can overflow through both paths and are still compared exactly after MPFR conversion. NaN, infinity, and negative zero are skipped.

## Test/build signals
Building and running `exp10_fuzz` validates base-10 exponential rounding against MPFR.
