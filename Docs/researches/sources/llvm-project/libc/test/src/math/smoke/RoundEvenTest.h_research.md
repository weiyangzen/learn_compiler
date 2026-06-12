# Research: sources/llvm-project/libc/test/src/math/smoke/RoundEvenTest.h

## Purpose
Defines reusable smoke tests for `roundeven` variants.

## Important APIs/Data Structures
`RoundEvenTest<T>` derives from `FEnvSafeTest`, declares typed constants, and accepts `T (*)(T)`.

## Control Flow
It verifies special numbers, already-rounded values, and fractional tie/non-tie cases that must round to the nearest even integer.

## Dependencies
Uses `FEnvSafeTest`, `FPMatcher`, `Test`, and `hdr/math_macros.h`.

## Integration Points
Concrete `roundeven*` smoke tests include this header and bind the type-specific libc function.

## Risks
Tie handling is the main risk: halfway values must choose the even integer rather than away-from-zero or current fenv behavior.

## Test/Build Signals
Passing tests show stable special-value handling and nearest-even fractional behavior.
