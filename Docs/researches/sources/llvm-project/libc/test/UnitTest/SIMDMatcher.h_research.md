# Research: sources/llvm-project/libc/test/UnitTest/SIMDMatcher.h

## Purpose
Defines SIMD floating-point expectation macros that compare native-vector lanes with existing FP matchers and can force each rounding mode around the comparison.

## Important APIs and Data Structures
macros `EXPECT_SIMD_EQ`, `EXPECT_SIMD_EQ_WITH_EXCEPTION`, `EXPECT_SIMD_EQ_ROUNDING_MODE`, `EXPECT_SIMD_EQ_ROUNDING_NEAREST`, `EXPECT_SIMD_EQ_ROUNDING_UPWARD`, `EXPECT_SIMD_EQ_ROUNDING_DOWNWARD`, `EXPECT_SIMD_EQ_ROUNDING_TOWARD_ZERO`, `EXPECT_SIMD_EQ_ALL_ROUNDING`.

## Control Flow
Callers consume this file through preprocessor expansion of `EXPECT_SIMD_EQ`, `EXPECT_SIMD_EQ_WITH_EXCEPTION`, `EXPECT_SIMD_EQ_ROUNDING_MODE`, `EXPECT_SIMD_EQ_ROUNDING_NEAREST`, `EXPECT_SIMD_EQ_ROUNDING_UPWARD`, `EXPECT_SIMD_EQ_ROUNDING_DOWNWARD`, `EXPECT_SIMD_EQ_ROUNDING_TOWARD_ZERO`, `EXPECT_SIMD_EQ_ALL_ROUNDING`, which injects matcher, fixture, or compatibility behavior at compile time.

## Dependencies
LLVM libc/test headers: `src/__support/FPUtil/FPBits.h`, `src/__support/macros/config.h`, `src/__support/macros/properties/architectures.h`, `test/UnitTest/FPMatcher.h`, `test/UnitTest/Test.h`, `hdr/math_macros.h`. 

## Integration Points
Shared by downstream LLVM libc unit tests through `test/UnitTest/...` includes and the selected test backend.

## Risks
The main risk is drift between the test assumptions and the public or internal contracts they are intended to validate.

## Test and Build Signals
Successful compilation/linking of dependent UnitTest targets is the primary build signal; runtime value appears through dependent matcher/logging assertions.
