# Research: sources/llvm-project/libc/fuzzing/math/exp2_fuzz.cpp

## Purpose
Fuzzes LLVM libc `exp2(double)` against MPFR.

## Important APIs/data structures
Uses `LIBC_NAMESPACE::exp2`, MPFR `mpfr_t`, and byte-decoded doubles.

## Control flow
The fuzzer skips NaN, infinity, and negative zero, computes `mpfr_exp2`, converts the rounded result to double, and traps if LLVM libc differs.

## Dependencies
Depends on `src/math/exp2.h`, MPFR wrapper, math predicates, memcpy, and iostream.

## Integration points
Registered as `exp2_fuzz` in math fuzzing CMake.

## Risks
Exact comparison is sensitive to overflow, underflow, and last-bit rounding behavior. Special values are not covered by this harness.

## Test/build signals
MPFR-enabled fuzzer execution should trap on incorrect accepted `exp2` inputs.
