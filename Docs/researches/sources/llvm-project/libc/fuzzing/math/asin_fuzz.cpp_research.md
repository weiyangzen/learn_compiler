# Research: sources/llvm-project/libc/fuzzing/math/asin_fuzz.cpp

## Purpose
Fuzzes LLVM libc `asin(double)` against MPFR.

## Important APIs/data structures
Uses `LIBC_NAMESPACE::asin`, MPFR `mpfr_t`, and `double` values decoded from the fuzzer byte stream.

## Control flow
For each double, the harness skips NaN, infinity, values outside `[-1, 1]`, and negative zero. It computes `mpfr_asin`, subnormalizes the MPFR result, converts to double, and traps on mismatch.

## Dependencies
Depends on `src/math/asin.h`, MPFR wrapper, memcpy, math predicates, and iostream logging.

## Integration points
Registered as `asin_fuzz` with `NEED_MPFR` in math fuzzing CMake.

## Risks
The comparison is exact, so any rounding divergence traps. Skipped special inputs rely on separate unit coverage.

## Test/build signals
`asin_fuzz` build and libFuzzer execution validate the implementation against MPFR for accepted domain inputs.
