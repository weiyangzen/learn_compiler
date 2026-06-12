# Research: sources/llvm-project/libc/test/src/math/RIntTest.h

## Purpose
Provides shared tests for rint-family rounding according to the active rounding mode.

## Important APIs/Data Structures
RIntTestTemplate<T>, RIntFunc, ROUNDING_MODES fenv constants, to_mpfr_rounding_mode, FPBits bounds, and LIST_RINT_TESTS.

## Control Flow
For each fenv rounding mode, sets the mode, checks special values, integral values, fractions, subnormal samples, and normal samples against MPFR rounding.

## Dependencies
Depends on CPP algorithm, FPUtil FEnvImpl/FPBits, FEnvSafeTest, FPMatcher, UnitTest, MPFRUtils, fenv_macros, and math_macros.

## Integration Points
Used by rint, rintf, rintl, rintf16, and rintbf16 CMake targets.

## Risks
The test changes global/thread fenv state, so FEnvSafeTest cleanup is essential. It checks rounded values but not every exception side effect.

## Test/Build Signals
Signals are specialNumbers, RoundNumbers, Fractions, SubnormalRange, and NormalRange passing for all rounding modes.
