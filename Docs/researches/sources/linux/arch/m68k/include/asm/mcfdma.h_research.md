# Research: sources/linux/arch/m68k/include/asm/mcfdma.h

## Purpose
Defines DMA register or cache-coherency support.

## Important APIs/Data Structures
- Constants/macros: `mcfdma_h`, `MCFDMA_SAR`, `MCFDMA_DAR`, `MCFDMA_DCR`, `MCFDMA_BCR`, `MCFDMA_DSR`, `MCFDMA_DIVR`, `MCFDMA_DCR_INT`, `MCFDMA_DCR_EEXT`, `MCFDMA_DCR_CS`

## Control Flow
It then exposes compile-time constants and inline selection logic rather than runtime control flow.

## Dependencies
- Dependencies are mostly implicit via the build system and compile-time configuration symbols visible in the surrounding arch tree.

## Integration Points
This header is consumed by arch/m68k C or assembly code and by generic kernel subsystems that need an m68k-specific specialization.

## Risks
Hardware register headers are vulnerable to incorrect bit assignments or address definitions, which compile cleanly but misdrive devices at runtime.

## Test/Build Signals
Build signals are downstream compile success for the configurations that include this header. Runtime confidence depends on the subsystem that consumes the exported constants or inline helpers.
