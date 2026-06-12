# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/aeabi_idivmod.S

## Purpose
Implements ARM EABI signed 32-bit division returning quotient and remainder.

## Important APIs/Data Structures
Exports `__aeabi_idivmod` or MinGW `__rt_sdiv`; returns quotient in `r0` and remainder in `r1`.

## Control Flow
Thumb1 calls `__divsi3` then computes remainder as numerator minus quotient times denominator. Other modes allocate a stack remainder slot and call `__divmodsi4`.

## Dependencies
Includes `../assembly.h`; depends on `__divsi3` or `__divmodsi4`.

## Integration Points
ABI helper for signed integer division/modulo generated as a pair.

## Risks
Stack slot setup, PAC return path, and MinGW argument order are target-sensitive.

## Test/Build Signals
Test sign combinations, zero quotient, exact division, and divide-by-zero handling via lower helper.
