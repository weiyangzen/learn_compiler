# Research: sources/llvm-project/libc/src/__support/FPUtil/x86_64/NextUpDownLongDouble.h

## Purpose
Provides a templated x86 float80 `nextupdown<IsDown>` helper for stepping one representable `long double` toward positive or negative infinity.

## Important APIs/Data Structures
The main API is `template <bool IsDown> long double nextupdown(long double x)`. It uses `FPBits<long double>`, `Sign`, `StorageType`, and mantissa/exponent manipulation.

## Control Flow
The function chooses the terminal sign from `IsDown`, returns NaNs and already-terminal max normal/infinity unchanged, maps zero to the signed minimum subnormal, then increments or decrements the representation depending on whether the input sign matches the stepping direction. Mantissa overflow and underflow are handled by adjusting exponent and mantissa explicitly.

## Dependencies
It depends on `FPBits`, attributes/config macros, and x86 architecture guards.

## Integration Points
This helper underlies x86 long double implementations of nextup/nextdown-style libc functions.

## Risks
The file does not raise fenv exceptions; callers expecting nextafter-like underflow/inexact signaling need a different helper or additional handling. Float80 explicit mantissa boundaries require specialized carry/borrow logic.

## Test/Build Signals
Tests should cover zero, signed directions, NaNs, infinities, maximum normal terminal values, mantissa carry/borrow, and normal/subnormal boundaries for both `IsDown` values.
