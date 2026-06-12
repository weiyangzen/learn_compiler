# Research: sources/llvm-project/libc/test/src/math/smoke/NextDownTest.h

## Purpose
Provides a compact reusable test fixture for `nextdown` functions.

## Important APIs/Data Structures
`NextDownTestTemplate<T>` derives from `FEnvSafeTest`, declares typed special constants, and accepts `T (*)(T)`.

## Control Flow
The fixture checks NaN preservation and boundary movement downward from zero, infinities, and finite extremes.

## Dependencies
Uses `FEnvSafeTest`, `FPMatcher`, and `Test`.

## Integration Points
Concrete `nextdown*` smoke tests include this header and invoke its helper methods with the libc function.

## Risks
The highest-risk cases are signed-zero transitions, stepping from negative zero, and saturation at negative infinity.

## Test/Build Signals
Runtime failures show incorrect one-step downward movement or mishandled special values.
