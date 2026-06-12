# Research: sources/llvm-project/libc/test/src/math/RoundTest.h

## Purpose
Provides shared tests for round-family half-away-from-zero rounding.

## Important APIs/Data Structures
RoundTest<T>, RoundFunc, LIST_ROUND_TESTS, special constants, and MPFR Operation::Round.

## Control Flow
Checks special values, already integral values, representative fractions including half cases, then samples storage values and compares to MPFR.

## Dependencies
Depends on CPP algorithm, FEnvSafeTest, FPMatcher, UnitTest, MPFRUtils, and math_macros.

## Integration Points
Used by round, roundf, roundl, and roundf16 targets in math/CMakeLists.txt.

## Risks
Decimal literal representation can affect near-half examples. Macro test name RoundedNubmers is misspelled.

## Test/Build Signals
Signals are SpecialNumbers, RoundedNubmers, Fractions, and Range passing.
