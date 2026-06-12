# Research: sources/llvm-project/libc/test/src/math/DivTest.h

## Purpose
Defines reusable MPFR-based tests for floating division variants with configurable input and output types.

## Important APIs/Data Structures
DivTest<OutType, InType>, DivFunc, FPBits-derived normal/subnormal bounds, and LIST_DIV_TESTS.

## Control Flow
Samples subnormal and normal storage ranges with x ascending and y descending, compares func(x,y) to MPFR Operation::Div under all rounding modes.

## Dependencies
Depends on FEnvSafeTest, FPMatcher, UnitTest, and MPFRUtils.

## Integration Points
Used by fdiv, ddivl, f16div, bf16div, and related math CMake test registrations.

## Risks
STEP can be zero for very small ranges if not protected, unlike AddTest's max guard; formats with narrow subnormal ranges need attention.

## Test/Build Signals
Signals are SubnormalRange and NormalRange passing under all rounding modes.
