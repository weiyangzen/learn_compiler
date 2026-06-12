# Research: sources/llvm-project/libc/test/shared/shared_math_test.cpp

## Purpose
Runtime unit tests for shared math wrappers across supported floating-point formats.

## Important APIs/data structures
Uses `shared/math.h`, `test/UnitTest/FPMatcher.h`, and test cases for Float16, float, double, long double, Float128, and BFloat16 groups.

## Control flow
Each `TEST` group calls many shared math APIs with representative values and checks numeric or floating-point matcher results.

## Dependencies
Depends on shared math implementation targets and FP matcher infrastructure from the libc unit test framework.

## Integration points
Provides runtime companion coverage to the constexpr test for shared math APIs.

## Risks
Floating-point availability and expected behavior can vary with target type support and rounding semantics.

## Test/build signals
Passing unit tests across all enabled type groups indicate shared math wrappers dispatch and compute expected results.
