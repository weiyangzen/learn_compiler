# Research: sources/llvm-project/libc/test/src/math/FMaxTest.h

## Purpose
Provides shared tests for fmax-family maximum selection.

## Important APIs/Data Structures
FMaxTest<T>, FMaxFunc, LIST_FMAX_TESTS, special constants, and storage sampling.

## Control Flow
Covers NaN handling, positive and negative infinity cases, signed-zero ordering, and sampled finite ranges choosing the larger operand.

## Dependencies
Depends on FEnvSafeTest, FPMatcher, UnitTest, MPFRUtils, and math_macros.

## Integration Points
Used by fmax variant test sources registered in math/CMakeLists.txt.

## Risks
The file banner says fmin although the fixture tests fmax. Signed-zero behavior is explicitly encoded and can reveal implementation differences.

## Test/Build Signals
Signals are NaN, InfArg, NegInfArg, BothZero, and Range passing.
