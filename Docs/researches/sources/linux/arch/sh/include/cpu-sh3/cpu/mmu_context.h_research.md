# Research: sources/linux/arch/sh/include/cpu-sh3/cpu/mmu_context.h

## Purpose
Provides CPU-family MMU context constants or helper glue that complements the arch-level MMU context code.

## Important APIs/Data Structures
- Important macros and constants include `__ASM_CPU_SH3_MMU_CONTEXT_H`, `MMU_PTEH`, `MMU_PTEL`, `MMU_TTB`, `MMU_TEA`, `MMUCR`, `MMUCR_TI`, `MMU_TLB_ADDRESS_ARRAY`, ....

## Control Flow
- There is no standalone runtime body here; consumers incorporate the definitions inline or at compile time.
- The key flow occurs during context allocation and task switches, where the definitions here determine how ASIDs or context IDs are assigned and recycled.

## Dependencies
- The file has no direct `#include` lines, so its dependencies are mostly implicit through assembler context, surrounding architecture headers, or external declarations.
- Compile-time behavior is gated by configuration symbols such as `CONFIG_CPU_SUBTYPE_SH7705`, `CONFIG_CPU_SUBTYPE_SH7706`, `CONFIG_CPU_SUBTYPE_SH7707`, `CONFIG_CPU_SUBTYPE_SH7709`, `CONFIG_CPU_SUBTYPE_SH7710`, `CONFIG_CPU_SUBTYPE_SH7712`, `CONFIG_CPU_SUBTYPE_SH7720`, `CONFIG_CPU_SUBTYPE_SH7721`.
- CPU-family headers in this subtree are typically consumed through higher-level `asm/` selector headers, so they depend on the active SH CPU family chosen at build time.

## Integration Points
- This CPU-specific header feeds the SH architecture selector headers, board support code, or drivers for the matching SoC family.
- Scheduler and MM context-switch paths depend on these definitions when rotating address-space identifiers.

## Risks
- MMU context mistakes can leak address-space state across tasks or cause stale TLB entries to survive switches.

## Test/Build Signals
- Compile-time consumers should resolve exported constants such as `__ASM_CPU_SH3_MMU_CONTEXT_H`, `MMU_PTEH`, `MMU_PTEL`, `MMU_TTB`, `MMU_TEA`, `MMUCR`, ... without falling back to generic definitions.
- File shape signal: this header is 42 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
