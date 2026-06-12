# Research: sources/linux/arch/arm/mach-footbridge/dma-isa.c

## Purpose
This file exists to iSA DMA primitives; Taken from various sources, including:; linux/include/asm/dma.h: Defines for using and allocating dma channels.

## Important APIs/Data Structures
Primary routines: `isa_get_dma_residue`, `isa_enable_dma`, `isa_disable_dma`, `isa_dma_init`.
Named data structures: `dma_data_direction`.
Notable constants/macros: `ISA_DMA_MASK`, `ISA_DMA_MODE`, `ISA_DMA_CLRFF`, `ISA_DMA_PGHI`, `ISA_DMA_PGLO`, `ISA_DMA_ADDR`, `ISA_DMA_COUNT`.

## Control Flow
Execution centers on routines such as `isa_get_dma_residue`, `isa_enable_dma`, `isa_disable_dma`, `isa_dma_init`. Ordering is driven by generic ARM init callbacks, board init, or subsystem registration rather than by a standalone loop.

## Dependencies
Direct code dependencies: `linux/dma-map-ops.h`, `linux/ioport.h`, `linux/init.h`, `linux/dma-mapping.h`, `linux/io.h`, `asm/dma.h`, `asm/mach/dma.h`, `asm/hardware/dec21285.h`.
The file also depends on generic ARM machine infrastructure and sibling `mach-footbridge` sources that provide the helpers or declarations referenced by its local includes.

## Integration Points
Call-level integration surfaces include `isa_get_dma_residue`, `isa_enable_dma`, `isa_disable_dma`, `isa_dma_init` when those symbols are referenced from other files or callback tables.

## Risks
- The main risk is tight coupling to neighboring machine code and ARM platform conventions that are only loosely enforced by the type system.

## Test/Build Signals
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.
