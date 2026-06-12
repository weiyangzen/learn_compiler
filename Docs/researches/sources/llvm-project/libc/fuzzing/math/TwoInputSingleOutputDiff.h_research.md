# Research: sources/llvm-project/libc/fuzzing/math/TwoInputSingleOutputDiff.h

## Purpose
Provides a template helper for differential fuzzing of two-input, one-output functions.

## Important APIs/data structures
Defines `TwoInputSingleOutputFunc<T1,T2>` and `TwoInputSingleOutputDiff`.

## Control flow
The helper checks the input size, reads `T1` and `T2` from the byte buffer, calls both functions, and traps if `ValuesEqual` reports a mismatch.

## Dependencies
Depends on `fuzzing/math/Compare.h` and standard size/integer types.

## Integration points
Used by math differential fuzzers for functions such as hypot, remainder, fdim, ldexp, and nextafter.

## Risks
The helper reads typed values through `reinterpret_cast`, carrying alignment and representation assumptions. Exact comparison may flag permitted platform differences.

## Test/build signals
Differential fuzzer traps are the signal for mismatched two-input function behavior.
