# Research: sources/llvm-project/libc/fuzzing/math/exp_fuzz.cpp

## Purpose
Fuzzes LLVM libc `exp(double)` against MPFR.

## Important APIs/data structures
Uses `LIBC_NAMESPACE::exp`, MPFR `mpfr_t`, and double inputs.

## Control flow
The fuzzer decodes doubles, skips NaN, infinity, and negative zero, computes `mpfr_exp`, subnormalizes, converts to double, and traps on exact mismatch.

## Dependencies
Depends on `src/math/exp.h`, MPFR wrapper, math predicates, memcpy, and iostream diagnostics.

## Integration points
Registered as `exp_fuzz` with `NEED_MPFR`.

## Risks
Strict equality can flag single-ulp errors and exceptional overflow/underflow differences. Special cases are deliberately filtered.

## Test/build signals
The fuzzer validates accepted `exp` results against MPFR during libFuzzer runs.
