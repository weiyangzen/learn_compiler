# Research: sources/llvm-project/libc/test/src/math/LogbTest.h

## Purpose
Provides shared tests for logb-family exponent extraction returning floating values.

## Important APIs/Data Structures
LogbTest<T>, LogbFunc, HIDDEN_BIT, LIST_LOGB_TESTS, FPUtil exponent helpers, and special constants.

## Control Flow
Checks NaN, infinities, zeros, powers of two, selected integers, then samples finite storage values and verifies exponent relation through FPUtil.

## Dependencies
Depends on FPUtil ManipulationFunctions, FEnvSafeTest, FPMatcher, UnitTest, MPFRUtils, and math_macros.

## Integration Points
Used by logb variant tests in the math suite.

## Risks
Zero behavior expects negative infinity; FP exception side effects are not asserted here. Range sampling skips zero/inf/NaN.

## Test/Build Signals
Signals are SpecialNumbers, PowersOfTwo, SomeIntegers, and InRange passing.
