# Research: sources/llvm-project/libc/test/src/math/smoke/LdExpTest.h

## Purpose
This header provides shared ldexp/scalbn-style tests for multiplying floating values by powers of two, including overflow, underflow, and subnormal transitions.

## Important APIs/Data Structures
LdExpTestTemplate<T, U> derives from FEnvSafeTest and uses FPBits<T>, NormalFloat<T>, StorageType, Sign, and LdExpFunc as T (*)(T, U). It defines constants for infinities, zeros, NaN, and a normalized mantissa.

## Control Flow
The helper methods check special values across extreme exponents, exact powers of two, overflow to signed infinity, underflow to signed zero from normal and subnormal inputs, and normal operation by comparing against multiplication/division by constructed powers of two.

## Dependencies
Dependencies include stdint_proxy, cpp::min, limits, FPBits, NormalFloat, FEnvSafeTest, FPMatcher, and UnitTest.

## Integration Points
LIST_LDEXP_TESTS instantiates the shared cases for ldexp-like functions. ScalbnTest.h also reuses this template with a different exponent type.

## Risks
Risks include exponent type width, long-vs-int extreme handling, target support for long double without wide integer shifts, and exact signed-zero behavior at underflow boundaries.

## Test/Build Signals
Signals are exact preservation of NaN/infinities/zeros, correct arithmetic for small shifts, expected infinity on overflow, zero on deep underflow, and explicit validation that some large shifts produce subnormals rather than zero.
