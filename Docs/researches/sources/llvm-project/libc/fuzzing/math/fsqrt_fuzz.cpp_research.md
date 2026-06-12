# Research: sources/llvm-project/libc/fuzzing/math/fsqrt_fuzz.cpp

## Purpose
Fuzzes LLVM libc `fsqrt` against MPFR-derived single-precision results.

## Important APIs/data structures
Uses `LIBC_NAMESPACE::fsqrt`, MPFR input/output variables, and double inputs converted to float reference results.

## Control flow
The fuzzer skips NaN, infinity, negative values, and negative zero, computes MPFR square root, converts the reference to `float`, and traps on mismatch with `fsqrt`.

## Dependencies
Depends on `src/math/fsqrt.h`, MPFR wrapper, math predicates, memcpy, and iostream.

## Integration points
Registered as `fsqrt_fuzz` in math fuzzing CMake.

## Risks
The harness tests a double input to float output path, so conversion behavior is part of the contract. Negative and special cases are not exercised here.

## Test/build signals
MPFR-backed runs trap on incorrect single-precision square-root outputs.
