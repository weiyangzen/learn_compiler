# Research: sources/llvm-project/libc/test/src/math/LdExpTest.h

## Purpose
Provides shared tests for ldexp-family exponent scaling.

## Important APIs/Data Structures
LdExpTestTemplate<T>, LdExpFunc, FPBits, NormalFloat, StorageType, MANTISSA, and LIST_LDEXP_TESTS.

## Control Flow
Checks special values across exponent choices, powers of two, overflow to infinities, underflow to signed zero from normal/subnormal inputs, normal scaling, subnormal production, and overflow boundaries.

## Dependencies
Depends on CPP limits, FPBits, NormalFloat, FEnvSafeTest, FPMatcher, UnitTest, math_macros, and stdint_proxy.

## Integration Points
Used by ldexp variant test sources registered in math/CMakeLists.txt.

## Risks
Exponent limits and storage assumptions are type-sensitive, especially for subnormal and long-double formats.

## Test/Build Signals
Signals are SpecialNumbers, PowersOfTwo, OverFlow, UnderflowToZeroOnNormal, UnderflowToZeroOnSubnormal, and NormalOperation passing.
