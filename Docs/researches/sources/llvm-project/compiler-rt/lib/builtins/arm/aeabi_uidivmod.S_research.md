# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/aeabi_uidivmod.S

## Purpose
Implements ARM EABI unsigned 32-bit division returning quotient and remainder.

## Important APIs/Data Structures
Exports `__aeabi_uidivmod` or MinGW `__rt_udiv`; returns quotient in `r0`, remainder in `r1`.

## Control Flow
Thumb1 has a fast denominator-larger case and otherwise calls `__aeabi_uidiv` then computes remainder. Other modes call `__udivmodsi4` with a stack remainder pointer.

## Dependencies
Includes `../assembly.h`; depends on `__aeabi_uidiv` or `__udivmodsi4`.

## Integration Points
ABI target for unsigned divmod code generation.

## Risks
Divide-by-zero behavior is delegated; MinGW argument swapping must match that ABI.

## Test/Build Signals
Test denominator larger, exact division, large unsigned values, and zero denominator policy.
