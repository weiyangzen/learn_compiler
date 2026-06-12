# Research: sources/linux/arch/parisc/include/asm/dma-mapping.h

## Purpose
Architecture shim that pulls PARISC DMA mapping declarations into the generic DMA API.

## Important APIs/Data Structures
Defined inline/local routines: `get_arch_dma_ops`.

## Control Flow
There is almost no local flow; the header largely forwards to the PARISC DMA definitions and generic DMA interfaces.

## Dependencies
Dependencies are intentionally minimal and mostly come from whichever source file includes this header.

## Integration Points
Used by driver DMA call sites and the generic DMA subsystem when compiling for PARISC.

## Risks
If the wrapper stops matching the generic DMA expectations, driver builds fail or runtime DMA setup uses the wrong arch hooks.

## Test/Build Signals
Signals are successful inclusion from common DMA users and linker resolution of the exported DMA operations.
