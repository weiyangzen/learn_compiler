# Research: sources/linux/arch/sh/include/cpu-sh3/cpu/dma.h

## Purpose
Defines SH DMA metadata, register access helpers, and channel/controller declarations consumed by the DMA engine implementation.

## Important APIs/Data Structures
- Important macros and constants include `__ASM_CPU_SH3_DMA_H`, `SH_DMAC_BASE0`, `DMTE0_IRQ`, `DMTE4_IRQ`.
- Direct include dependencies visible in the file are `<linux/sh_intc.h>`.

## Control Flow
- There is no standalone runtime body here; consumers incorporate the definitions inline or at compile time.
- Most behavior is declarative; runtime code elsewhere interprets these register offsets, bit definitions, or IDs when programming the hardware block.

## Dependencies
- Direct include dependencies are `<linux/sh_intc.h>`.
- Compile-time behavior is gated by configuration symbols such as `CONFIG_CPU_SUBTYPE_SH7710`, `CONFIG_CPU_SUBTYPE_SH7712`, `CONFIG_CPU_SUBTYPE_SH7720`, `CONFIG_CPU_SUBTYPE_SH7721`.
- CPU-family headers in this subtree are typically consumed through higher-level `asm/` selector headers, so they depend on the active SH CPU family chosen at build time.

## Integration Points
- This CPU-specific header feeds the SH architecture selector headers, board support code, or drivers for the matching SoC family.
- The definitions here are typically consumed by architecture setup code or platform drivers that program the named hardware block.

## Risks
- Register-definition errors are difficult to validate without the exact target hardware and often fail as hangs or nonresponsive peripherals.

## Test/Build Signals
- Compile-time consumers should resolve exported constants such as `__ASM_CPU_SH3_DMA_H`, `SH_DMAC_BASE0`, `DMTE0_IRQ`, `DMTE4_IRQ` without falling back to generic definitions.
- File shape signal: this header is 19 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
