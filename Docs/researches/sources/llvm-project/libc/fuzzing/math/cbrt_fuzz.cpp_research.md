# Research: sources/llvm-project/libc/fuzzing/math/cbrt_fuzz.cpp

## Purpose
Fuzzes LLVM libc `cbrt(double)` against MPFR.

## Important APIs/data structures
Uses `LIBC_NAMESPACE::cbrt`, MPFR `mpfr_t`, and double inputs from fuzz data.

## Control flow
The harness reads doubles, skips NaN, infinity, and negative zero, computes `mpfr_cbrt`, and traps when the LLVM libc result differs from the rounded MPFR value.

## Dependencies
Depends on `src/math/cbrt.h`, MPFR wrapper, math predicates, memcpy, and iostream diagnostics.

## Integration points
Registered as `cbrt_fuzz` in the math fuzzer CMake file.

## Risks
Exact MPFR equality may expose rounding differences; negative zero is skipped because unit tests cover signed zero.

## Test/build signals
Running the fuzzer should find traps for incorrect cube-root results on accepted finite inputs.
