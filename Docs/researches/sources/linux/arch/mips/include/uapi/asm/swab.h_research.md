# Research: sources/linux/arch/mips/include/uapi/asm/swab.h

## Purpose
Provides MIPS-optimized byte-swap intrinsics that let generic code use architecture-specific instructions when the selected ISA level supports them.

## Important APIs/Data Structures
Important APIs are the inline `__arch_swab16`, `__arch_swab32`, and, on 64-bit builds, `__arch_swab64`, plus the `__SWAB_64_THRU_32__` capability marker.

## Control Flow
The header gates the optimized implementations on non-MIPS16 and R2-or-newer/Loongson conditions, then uses `wsbh`, `rotr`, `dsbh`, and `dshd` instruction sequences to produce constant-time swaps.

## Dependencies
Depends on `linux/compiler.h`, `linux/types.h`, compiler support for inline assembly, and ISA feature macros such as `__mips_isa_rev` and `_MIPS_ARCH_LOONGSON3A`.

## Integration Points
Used indirectly by generic endian helpers, networking, storage, and filesystem code whenever compile-time or inline architecture swapping is available on MIPS.

## Risks
Instruction selection is ISA-sensitive. Enabling these helpers on an unsupported core or ISA mode would cause illegal instructions, while incorrect constraints would silently miscompile endian conversions.

## Test/Build Signals
Build signals are assembly acceptance under the targeted MIPS ISA variants. Runtime confidence comes from endian-conversion unit coverage and broad subsystem use rather than dedicated tests in this file.
