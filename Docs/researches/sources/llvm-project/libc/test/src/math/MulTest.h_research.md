# Research: sources/llvm-project/libc/test/src/math/MulTest.h

## Purpose
Defines reusable MPFR-based tests for floating multiplication variants.

## Important APIs/Data Structures
MulTest<OutType, InType>, MulFunc, FPBits-derived bounds, and LIST_MUL_TESTS.

## Control Flow
Samples subnormal and normal ranges with x ascending and y descending, then compares func(x,y) to MPFR Operation::Mul across all rounding modes.

## Dependencies
Depends on libc rand/srand headers, FEnvSafeTest, FPMatcher, UnitTest, and MPFRUtils.

## Integration Points
Used by fmul, dmull, f16mul, bf16mul, and related math CMake targets.

## Risks
STEP lacks a max guard, so very small storage ranges must still produce a usable step. Includes rand/srand though shown loops are deterministic.

## Test/Build Signals
Signals are SubnormalRange and NormalRange passing under all rounding modes.
