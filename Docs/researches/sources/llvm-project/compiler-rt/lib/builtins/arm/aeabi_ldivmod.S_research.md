# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/aeabi_ldivmod.S

## Purpose
Implements ARM EABI signed 64-bit division returning quotient and remainder.

## Important APIs/Data Structures
Exports `__aeabi_ldivmod` or MinGW `__rt_sdiv64`; returns quotient in `r0:r1` and remainder in `r2:r3`.

## Control Flow
Builds a stack area with a pointer to remainder storage, optionally swaps MinGW argument order, calls `__divmoddi4`, loads the remainder pair, restores stack, and returns.

## Dependencies
Includes `../assembly.h`; depends on `__divmoddi4`.

## Integration Points
Runtime helper for 64-bit signed divmod on 32-bit ARM.

## Risks
Register-pair ordering and stack alignment are ABI-critical.

## Test/Build Signals
Cross-check quotient/remainder for signed 64-bit edge cases and MinGW naming.
