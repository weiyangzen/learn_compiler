# Research: sources/llvm-project/libc/test/src/math/RoundEvenTest.h

## Purpose
Provides shared tests for roundeven-family ties-to-even rounding.

## Important APIs/Data Structures
RoundEvenTest<T>, RoundEvenFunc, LIST_ROUNDEVEN_TESTS, special constants, and MPFR Operation::RoundEven.

## Control Flow
Checks special values, already-rounded integers, representative fractional and half-way cases, then samples storage values and compares to MPFR round-even behavior.

## Dependencies
Depends on CPP algorithm, FEnvSafeTest, FPMatcher, UnitTest, MPFRUtils, and math_macros.

## Integration Points
Used by roundeven, roundevenf, roundevenl, and roundevenf16 targets in math/CMakeLists.txt.

## Risks
Half-way expectations are sensitive to binary representation of decimal literals. Macro test name RoundedNubmers is misspelled.

## Test/Build Signals
Signals are SpecialNumbers, RoundedNubmers, Fractions, and Range passing.
