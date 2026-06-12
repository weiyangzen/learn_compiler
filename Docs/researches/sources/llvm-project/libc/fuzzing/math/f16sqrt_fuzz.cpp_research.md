# Research: sources/llvm-project/libc/fuzzing/math/f16sqrt_fuzz.cpp

## Purpose
Fuzzes LLVM libc `f16sqrt` against MPFR-derived half-precision results.

## Important APIs/data structures
Uses `LIBC_NAMESPACE::f16sqrt`, MPFR input/output variables, `float16`, and double inputs as the source domain.

## Control flow
The fuzzer reads doubles, skips NaN, infinity, negative values, and negative zero, computes MPFR square root at higher precision, converts to `float16`, and traps if `f16sqrt` differs.

## Dependencies
Depends on `src/math/f16sqrt.h`, MPFR wrapper, math predicates, memcpy, and iostream diagnostics.

## Integration points
Registered as `f16sqrt_fuzz` with `NEED_MPFR`.

## Risks
Conversion from MPFR result through `mpfr_get_d` into `float16` is part of the reference path. Domain filtering avoids negative and special inputs.

## Test/build signals
The fuzzer validates half-precision square-root output for accepted nonnegative finite inputs.
