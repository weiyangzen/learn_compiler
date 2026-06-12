# Research: sources/llvm-project/libc/test/src/math/NearbyIntTest.h

## Purpose
Provides shared tests for nearbyint-family rounding without inexact signaling checks.

## Important APIs/Data Structures
NearbyIntTestTemplate<T>, NearbyIntFunc, ROUNDING_MODES as MPFR rounding modes, FPBits bounds, and LIST_NEARBYINT_TESTS.

## Control Flow
For each rounding mode, sets the mode, checks integral values and fractions against mpfr::round, then samples subnormal and normal ranges with MPFR comparison.

## Dependencies
Depends on CPP algorithm/array, FEnvSafeTest, FPMatcher, UnitTest, and MPFRUtils.

## Integration Points
Used by nearbyint, nearbyintf, nearbyintl, nearbyintf16, and nearbyintbf16 CMake targets.

## Risks
The template compares values but does not assert that FE_INEXACT remains clear, which is a semantic distinction for nearbyint.

## Test/Build Signals
Signals are RoundNumbers, Fractions, SubnormalRange, and NormalRange passing across rounding modes.
