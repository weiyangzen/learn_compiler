# Research: sources/llvm-project/libc/test/src/math/FDimTest.h

## Purpose
Provides a shared fixture for fdim-family positive-difference behavior.

## Important APIs/Data Structures
FDimTestTemplate<T>, FuncPtr, FPBits, StorageType, Sign constants, and helper methods for NaN, infinity, zero, and in-range cases.

## Control Flow
Checks NaN propagation, infinity combinations, negative infinity combinations, signed-zero pairs, then samples finite x/y values and expects x-y when x>y or positive zero otherwise.

## Dependencies
Depends on math_macros, FPUtil BasicOperations/FPBits, FEnvSafeTest, FPMatcher, and UnitTest.

## Integration Points
Consumed by fdim variant tests registered in math/CMakeLists.txt outside this listed source set.

## Risks
The file does not define a LIST_* macro in the shown source, so consumers must instantiate methods manually or through another wrapper. It also uses direct x-y comparison rather than MPFR.

## Test/Build Signals
Signals are consumer-defined TEST_F cases passing each helper method.
