# Research: sources/llvm-project/libc/fuzzing/math/expm1_fuzz.cpp

## Purpose
Fuzzes LLVM libc `expm1(double)` against MPFR.

## Important APIs/data structures
Uses `LIBC_NAMESPACE::expm1`, MPFR `mpfr_t`, and double inputs.

## Control flow
The fuzzer skips NaN, infinity, and negative zero, computes `mpfr_expm1`, converts to double after subnormalization, and traps on mismatch.

## Dependencies
Depends on `src/math/expm1.h`, MPFR wrapper, math predicates, memcpy, and iostream.

## Integration points
Registered as `expm1_fuzz` in the math fuzzing CMake file.

## Risks
`expm1` is sensitive near zero; exact MPFR comparison can reveal cancellation or rounding issues. Negative zero is skipped for unit-test coverage.

## Test/build signals
Running the MPFR-backed fuzzer should trap on incorrect accepted `expm1` outputs.
