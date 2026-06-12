# Research: sources/llvm-project/libc/src/__support/FPUtil/x86_64/NextAfterLongDouble.h

## Purpose
Implements `nextafter(long double, long double)` for x86 extended precision, including explicit handling of float80 normal/subnormal boundaries.

## Important APIs/Data Structures
The exported API is `fputil::nextafter(long double from, long double to)`. It uses `FPBits<long double>`, `StorageType`, mantissa masks, and `raise_except_if_required`.

## Control Flow
The function returns NaN operands directly, returns `to` when values compare equal, normalizes pseudo-subnormal encodings, and then increments or decrements the raw representation depending on sign and target direction. It handles transitions between max subnormal and min normal separately because float80 has an explicit integer bit, raises overflow/inexact when stepping to infinity, and raises underflow/inexact for subnormal results without an implicit bit.

## Dependencies
It depends on architecture guards, stdint proxy, bit helpers, `FEnvImpl`, `FPBits`, and config macros.

## Integration Points
This is the x86 long double backend for libc `nextafterl`-style functions where generic integer stepping is insufficient for x87 encoding.

## Risks
Float80 pseudo-subnormal and explicit implicit-bit behavior makes boundary logic fragile. Returning early after exponent carry paths can bypass the final underflow check by design. Exception behavior at overflow and underflow boundaries needs exact conformance tests.

## Test/Build Signals
Tests should include signed zero starts, NaNs, equal values, positive and negative normal/subnormal boundaries, max finite to infinity, min subnormal directions, pseudo-subnormal inputs, and FE_OVERFLOW/FE_UNDERFLOW/FE_INEXACT flags.
