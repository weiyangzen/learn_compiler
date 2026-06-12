# Research: sources/llvm-project/libc/fuzzing/math/log2_fuzz.cpp

## Purpose
Fuzzes LLVM libc `log2(double)` against MPFR.

## Important APIs/data structures
Uses `LIBC_NAMESPACE::log2`, MPFR `mpfr_t`, and double inputs.

## Control flow
The fuzzer skips NaN, infinity, negative inputs, and negative zero, computes `mpfr_log2`, converts to double, and traps on mismatch.

## Dependencies
Depends on `src/math/log2.h`, MPFR wrapper, math predicates, memcpy, and iostream.

## Integration points
Registered as `log2_fuzz` in math fuzzing CMake.

## Risks
Negative-domain behavior is not covered. Exact comparison catches subtle rounding differences.

## Test/build signals
Running the MPFR-backed fuzzer validates accepted base-2 logarithm outputs.
