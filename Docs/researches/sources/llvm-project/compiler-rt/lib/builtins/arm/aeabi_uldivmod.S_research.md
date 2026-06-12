# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/aeabi_uldivmod.S

## Purpose
Implements ARM EABI unsigned 64-bit division returning quotient and remainder.

## Important APIs/Data Structures
Exports `__aeabi_uldivmod` or MinGW `__rt_udiv64`; returns quotient in `r0:r1`, remainder in `r2:r3`.

## Control Flow
Allocates stack remainder storage, passes its pointer to `__udivmoddi4`, loads the remainder pair, restores preserved registers, and returns.

## Dependencies
Includes `../assembly.h`; depends on `__udivmoddi4`.

## Integration Points
Runtime helper for unsigned 64-bit divmod on 32-bit ARM.

## Risks
ABI register-pair order and PAC return handling are easy to regress.

## Test/Build Signals
Unsigned edge tests around powers of two, maximum values, and ABI symbol variants.
