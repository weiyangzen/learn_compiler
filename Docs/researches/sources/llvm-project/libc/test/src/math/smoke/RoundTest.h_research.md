# Research: sources/llvm-project/libc/test/src/math/smoke/RoundTest.h

## Purpose
Provides common smoke tests for `round` functions, which round halfway cases away from zero.

## Important APIs/Data Structures
`RoundTest<T>` is a `FEnvSafeTest` fixture with a `T (*)(T)` function pointer and typed special constants.

## Control Flow
The fixture checks special values, exact integer inputs, and fractional values around half-way boundaries.

## Dependencies
Uses `FEnvSafeTest`, `FPMatcher`, `Test`, and `hdr/math_macros.h`.

## Integration Points
Concrete `round*` smoke tests include this header for shared behavior across float, double, long double, and smaller formats.

## Risks
The function must ignore the active rounding mode and use away-from-zero half handling, while preserving signed zero and NaN behavior.

## Test/Build Signals
Passing tests indicate correct special values, integral passthrough, and fractional rounding direction.
