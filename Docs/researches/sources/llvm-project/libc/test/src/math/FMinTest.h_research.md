# Research: sources/llvm-project/libc/test/src/math/FMinTest.h

## Purpose
Provides shared tests for fmin-family minimum selection.

## Important APIs/Data Structures
FMinTest<T>, FMinFunc, LIST_FMIN_TESTS, special constants, and storage sampling.

## Control Flow
Covers NaN handling, infinity combinations, signed-zero ordering, and sampled finite ranges choosing the smaller operand.

## Dependencies
Depends on FPBits, FEnvSafeTest, FPMatcher, UnitTest, MPFRUtils, and math_macros.

## Integration Points
Used by fmin variant test sources registered in math/CMakeLists.txt.

## Risks
Signed-zero expectations are bit-sensitive. NaN behavior expects a numeric operand to win when only one operand is NaN.

## Test/Build Signals
Signals are NaN, InfArg, NegInfArg, BothZero, and Range passing.
