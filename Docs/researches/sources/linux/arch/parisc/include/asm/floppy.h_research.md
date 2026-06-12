# Research: sources/linux/arch/parisc/include/asm/floppy.h

## Purpose
Architecture header that defines PARISC PARISC floppy DMA and controller glue for the generic floppy driver.

## Important APIs/Data Structures
Defined inline/local routines: `floppy_hardint`, `fd_disable_dma`, `vdma_request_dma`, `vdma_nop`, `vdma_get_dma_residue`, `fd_request_irq`, `dma_mem_alloc`, `vdma_mem_alloc`, `_fd_dma_mem_free`, `_fd_chose_dma_mode`. Important macros/constants: `SW`, `CSW`, `fd_inb`, `fd_outb`, `fd_request_dma`, `fd_free_dma`, `fd_enable_irq`, `fd_disable_irq`, `fd_free_irq`, `fd_get_dma_residue`.

## Control Flow
Most logic is compile-time: macros, inline helpers, and declarations are selected by preprocessor guards and then inlined into callers.

## Dependencies
Direct include dependencies: `linux/sizes.h`, `linux/vmalloc.h`.

## Integration Points
Integrated by inclusion from PARISC platform code and generic kernel subsystems that need architecture-specific types, constants, or inline helpers.

## Risks
Because this is a shared architecture header, small macro or layout changes have wide blast radius across callers.

## Test/Build Signals
Signals are mostly indirect: successful inclusion in full-kernel builds and behavior of the subsystems that consume the declarations here.
