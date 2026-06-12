# Research: sources/llvm-project/libc/test/src/math/FloorTest.h

## Purpose
Provides shared tests for floor-family functions.

## Important APIs/Data Structures
FloorTest<T>, FloorFunc, LIST_FLOOR_TESTS, special constants, and MPFR Operation::Floor.

## Control Flow
Checks special values, already-integral inputs, representative positive and negative fractions, then samples the storage range and compares to MPFR.

## Dependencies
Depends on CPP algorithm, FEnvSafeTest, FPMatcher, UnitTest, MPFRUtils, and math_macros.

## Integration Points
Bound by floor, floorf, floorl, and floorf16 targets in math/CMakeLists.txt.

## Risks
The inherited test name RoundedNubmers is misspelled. Literal fraction cases depend on target type rounding.

## Test/Build Signals
Signals are SpecialNumbers, RoundedNubmers, Fractions, and Range passing.
