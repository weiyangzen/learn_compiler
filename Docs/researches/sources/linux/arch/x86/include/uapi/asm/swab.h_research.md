# Research: sources/linux/arch/x86/include/uapi/asm/swab.h

## Purpose
Provides optimized x86 byte-swap implementations for 32-bit and 64-bit values in the UAPI namespace.

## Important APIs/Data Structures
The relevant APIs are the inline functions `__arch_swab32()` and `__arch_swab64()` together with the macro exports `__arch_swab32` and `__arch_swab64`.

## Control Flow
Compile-time inlining selects the architecture-provided swap operations, letting callers use efficient byte-order conversion without function calls.

## Dependencies
Includes `linux/types.h` and `linux/compiler.h`.

## Integration Points
Supports endian-conversion helpers used by userspace code including exported Linux headers through the x86 path.

## Risks
Low semantic risk but broad blast radius: incorrect swapping would corrupt any binary protocol or on-disk format relying on these primitives.

## Test/Build Signals
Build signal is successful inlining/preprocessing. Runtime signal is correct endian conversion results in userspace consumers.
