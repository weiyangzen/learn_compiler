# Research: sources/linux/arch/x86/include/asm/imr.h

## Purpose
Defines Intel Quark IMR register constants and declares the range-removal helper for configuring isolated memory regions.

## Important APIs/Data Structures
- Exported or inline routines: `imr_remove_range`
- Important macros/constants: `_IMR_H`, `IMR_ESRAM_FLUSH`, `IMR_CPU_SNOOP`, `IMR_RMU`, `IMR_VC1_SAI_ID3`, `IMR_VC1_SAI_ID2`, `IMR_VC1_SAI_ID1`, `IMR_VC1_SAI_ID0`, `IMR_VC0_SAI_ID3`, `IMR_VC0_SAI_ID2`, `IMR_VC0_SAI_ID1`, `IMR_VC0_SAI_ID0` (plus 9 more in the file)

## Control Flow
Platform code composes SAI/CPU access masks and alignment rules from these macros, then uses the exported helper to tear down an IMR range when required.

## Dependencies
- Direct includes: `<linux/types.h>`.
- Build signal from the file itself: approximately 56 lines of declarations/macros, which indicates this header is mostly declarative.

## Integration Points
Used by Quark/X1000 platform code that programs IMRs to protect or expose memory windows to selected agents.

## Risks
IMR mistakes can lock the CPU out of needed memory or leave protection holes. Because the header is hardware-specific, correctness depends on exact bit encodings.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
