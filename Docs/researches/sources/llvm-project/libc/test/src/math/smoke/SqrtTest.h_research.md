# Research: sources/llvm-project/libc/test/src/math/smoke/SqrtTest.h

## Purpose
Defines common smoke tests for square-root helpers and functions.

## Important APIs/Data Structures
`SqrtTest<OutType, InType>` derives from `FEnvSafeTest` and accepts `OutType (*)(InType)`.

## Control Flow
The current helper focuses on special-number behavior: NaNs, infinities, signed zeros, and invalid negative finite inputs.

## Dependencies
Uses `FEnvSafeTest`, `FPMatcher`, and `Test`.

## Integration Points
Concrete `sqrt*` and generic sqrt smoke tests include this fixture and bind the relevant implementation.

## Risks
Negative zero must be preserved, positive infinity must pass through, and negative finite/infinite values must raise invalid with NaN output.

## Test/Build Signals
Passing tests confirm baseline special-value behavior and type-compatible function signatures.
