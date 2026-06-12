# Research: sources/llvm-project/libc/test/src/math/CopySignTest.h

## Purpose
Provides shared tests for copysign-family sign transfer.

## Important APIs/Data Structures
CopySignTest<T>, CopySignFunc, LIST_COPYSIGN_TESTS, special constants, and FPBits storage iteration.

## Control Flow
Checks NaN, infinities, and signed zero sign transfer, then samples finite values and asserts copying sign from -x or x yields -x or x.

## Dependencies
Depends on FEnvSafeTest, FPMatcher, UnitTest, MPFRUtils, and math_macros.

## Integration Points
Used by copysign variant tests registered from math CMake entries outside this listed subset.

## Risks
No include guard is visible in the file; duplicate inclusion would rely on build structure rather than header protection.

## Test/Build Signals
Signals are SpecialNumbers and Range passing with bit-sensitive signed-zero comparisons.
