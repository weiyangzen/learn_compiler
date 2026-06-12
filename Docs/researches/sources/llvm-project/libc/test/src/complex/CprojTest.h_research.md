# Research: sources/llvm-project/libc/test/src/complex/CprojTest.h

## Purpose
Defines the reusable CprojTest fixture for all complex projection variants. It centralizes the edge-case contract for cproj-family functions so the per-type test files only need to bind a concrete complex type and implementation symbol.

## Important APIs/Data Structures
Template parameters CFPT and FPT represent the complex floating type and scalar component type. The CprojFunc alias is a pointer to a projection implementation, and LIST_CPROJ_TESTS expands the fixture into SpecialNumbers and RoundedNumbers TEST_F cases.

## Control Flow
testSpecialNumbers exercises infinities in real and imaginary components, NaNs, denormals, signed zero, and finite values; infinite inputs must project to positive real infinity with signed zero imaginary part. testRoundedNumbers verifies ordinary finite complex values are returned unchanged.

## Dependencies
Depends on FEnvSafeTest, FPMatcher complex floating comparisons, UnitTest macros, and math_macros special constants. It uses C++ imaginary literals and assumes DECLARE_SPECIAL_CONSTANTS exposes FPBits-derived constants for FPT.

## Integration Points
Included by cproj_test.cpp, cprojf_test.cpp, cprojl_test.cpp, cprojf16_test.cpp, and cprojf128_test.cpp in this group. It is the shared behavioral layer between the libc complex implementation headers and the test harness.

## Risks
The assertions are intentionally bit-sensitive around signed zero and NaN payload/sign behavior. A target without the expected complex literal or extended floating support can fail at compile time before runtime behavior is reached.

## Test/Build Signals
Build signal is successful compilation of all macro instantiations. Runtime signal is passing SpecialNumbers and RoundedNumbers for every bound cproj variant; cprojf adds an additional MPC rounding check in its own source file.
