# Research: sources/llvm-project/libc/test/src/math/FmaTest.h

## Purpose
Defines reusable MPFR-based tests for fused multiply-add variants and narrowing FMA variants.

## Important APIs/Data Structures
FmaTestTemplate<OutType, InType>, FmaFunc, LIST_FMA_TESTS, LIST_NARROWING_FMA_TESTS, and FPBits-derived bounds.

## Control Flow
Samples subnormal and normal input ranges, constructs x/y/z triples with z near the output minimum normal, and compares func(x,y,z) to MPFR Operation::Fma under all rounding modes.

## Dependencies
Depends on libc rand/srand headers, FEnvSafeTest, FPMatcher, UnitTest, and MPFRUtils.

## Integration Points
Used by ffma, f16fma, bf16fma, dfmal, and related math CMake registrations.

## Risks
The source includes rand/srand but the shown range loops are deterministic. COUNT is lower than binary ops, so coverage is sampled rather than exhaustive.

## Test/Build Signals
Signals are SubnormalRange and NormalRange passing under all rounding modes.
