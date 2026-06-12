# Research: sources/llvm-project/libc/test/src/math/smoke/NextAfterTest.h

## Purpose
Defines shared smoke tests for `nextafter` variants that step from one floating-point value toward another.

## Important APIs/Data Structures
`NextAfterTestTemplate<T>` derives from `FEnvSafeTest`, uses `FPBits<T>` and `Sign`, and accepts `T (*)(T, T)`.

## Control Flow
The helper tests NaN propagation first, then boundary transitions among zeros, minimum subnormals, maximum finite values, and infinities.

## Dependencies
Uses `cpp::bit`, `FEnvImpl`, `FPBits`, `src/__support/sign.h`, fenv macros, `FEnvSafeTest`, `FPMatcher`, and `Test`.

## Integration Points
Concrete `nextafter*` smoke tests include this template and pass the target libc symbol.

## Risks
One-ULP stepping must update bit patterns exactly while raising overflow/underflow/inexact at the correct boundaries.

## Test/Build Signals
Passing tests confirm exact successor/predecessor behavior, NaN handling, and fenv signaling for edge transitions.
