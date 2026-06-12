# Research: sources/llvm-project/libc/fuzzing/math/nextafter_differential_fuzz.cpp

## Purpose
Differentially fuzzes LLVM libc `nextafter` and `nextafterf` against the platform C library.

## Important APIs/data structures
Uses `TwoInputSingleOutputDiff` for `float,float` and `double,double` pairs, with LLVM libc and system `nextafter` functions.

## Control flow
The fuzzer calls the helper for float and double variants on the same byte buffer. Each helper reads two inputs if enough bytes exist and traps on result mismatch.

## Dependencies
Depends on `TwoInputSingleOutputDiff.h`, LLVM libc nextafter headers, and system `<math.h>`.

## Integration points
Registered as `nextafter_differential_fuzz` by math CMake. Although `nextafterl` is included, this file does not invoke a long double comparison.

## Risks
Host-library comparison may reflect platform-specific floating behavior. The unused `nextafterl` include suggests either planned or omitted long double coverage.

## Test/build signals
Fuzzer runs trap on float or double `nextafter` differences between LLVM libc and the host library.
