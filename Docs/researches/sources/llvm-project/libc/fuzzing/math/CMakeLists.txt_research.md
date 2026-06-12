# Research: sources/llvm-project/libc/fuzzing/math/CMakeLists.txt

## Purpose
Registers LLVM libc math fuzzers and their dependencies.

## Important APIs/data structures
Uses `add_libc_fuzzer` for differential fuzzers and MPFR-backed fuzzers. Header dependencies include `Compare.h`, `RemQuoDiff.h`, `SingleInputSingleOutputDiff.h`, and `TwoInputSingleOutputDiff.h`.

## Control flow
CMake declares broad `math_differential_fuzz`, `nextafter_differential_fuzz`, and one fuzzer per selected math function. Most function-specific fuzzers use `NEED_MPFR`.

## Dependencies
Depends on many `libc.src.math.*` targets, FP utility targets, type traits, and MPFR for high-precision reference comparisons.

## Integration points
Included by the top-level fuzzing CMake file; it maps math source entrypoints to libFuzzer executables.

## Risks
MPFR availability gates many targets. The dependency list must stay synchronized with source includes, or fuzz target builds will fail.

## Test/build signals
Building the math fuzzer targets and running them with MPFR available validates the CMake wiring.
