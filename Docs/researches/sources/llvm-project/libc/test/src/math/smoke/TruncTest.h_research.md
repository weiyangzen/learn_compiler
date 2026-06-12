# Research: sources/llvm-project/libc/test/src/math/smoke/TruncTest.h

## Purpose
Defines reusable smoke tests for `trunc` functions.

## Important APIs/Data Structures
`TruncTest<T>` derives from `FEnvSafeTest`, declares typed special constants, and accepts `T (*)(T)`.

## Control Flow
The fixture checks special numbers, already-rounded values, and fractional values that must round toward zero.

## Dependencies
Uses `FEnvSafeTest`, `FPMatcher`, `Test`, and `hdr/math_macros.h`.

## Integration Points
Concrete `trunc*` smoke tests include this header and pass the type-specific libc function.

## Risks
The function must ignore the active rounding mode, preserve signed zero, and handle negative fractional values by moving toward zero rather than floor.

## Test/Build Signals
Passing tests confirm special-value behavior and deterministic toward-zero rounding.
