# Research: sources/llvm-project/libc/fuzzing/math/SingleInputSingleOutputDiff.h

## Purpose
Provides template helpers for differential fuzzing of one-input functions, including functions with pointer side effects.

## Important APIs/data structures
Defines `SingleInputSingleOutputFunc<T>`, `SingleInputSingleOutputDiff`, `SingleInputSingleOutputWithSideEffectFunc<T1,T2>`, and `SingleInputSingleOutputWithSideEffectDiff`.

## Control flow
Each helper checks that enough bytes exist, reads the input value from fuzzer data, calls both functions, and traps if results or side-effect outputs differ under `ValuesEqual`.

## Dependencies
Depends on `fuzzing/math/Compare.h` and standard size/integer types.

## Integration points
Used by the broad math differential fuzzer for ceil, floor, round, trunc, logb, sqrt, frexp, and modf families.

## Risks
Direct byte reinterpretation can be alignment-sensitive. Side-effect variables are uninitialized before calls, so compared functions must write them for all relevant paths.

## Test/build signals
Differential fuzz targets trap on return or side-effect mismatches.
