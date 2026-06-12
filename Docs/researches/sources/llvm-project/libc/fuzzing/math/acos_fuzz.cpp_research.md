# Research: sources/llvm-project/libc/fuzzing/math/acos_fuzz.cpp

## Purpose
Fuzzes LLVM libc `acos(double)` against MPFR.

## Important APIs/data structures
Uses `LIBC_NAMESPACE::acos`, MPFR `mpfr_t`, and fuzzer-provided `double` inputs.

## Control flow
The fuzzer reads doubles, skips NaN, infinity, values outside `[-1, 1]`, and negative zero, computes an MPFR rounded reference with `mpfr_acos`, and traps if LLVM libc's result differs.

## Dependencies
Depends on `src/math/acos.h`, MPFR wrapper headers, standard math predicates, memcpy, and iostream diagnostics.

## Integration points
Registered as `acos_fuzz` in the math fuzzing CMake file with `NEED_MPFR`.

## Risks
Strict equality to MPFR can expose last-bit differences. Domain filtering skips special cases covered by unit tests or outside accepted range.

## Test/build signals
Building and running `acos_fuzz` should trap on any non-MPFR-matching accepted input.
