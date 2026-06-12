# Research: sources/linux/arch/powerpc/include/asm/dma-direct.h

## Purpose
Defines the direct DMA address translation helpers for PowerPC devices that use a fixed arch DMA offset.

## Important APIs/data structures
`phys_to_dma()` adds `dev->archdata.dma_offset` to a physical address, and `dma_to_phys()` subtracts it.

## Control flow
There is no branching. Translation is pure arithmetic over the per-device offset stored in `struct dev_archdata`.

## Dependencies
Depends on `struct device` exposing `archdata.dma_offset`, which is defined in `asm/device.h`.

## Integration points
Used by the direct DMA mapping layer and drivers that need consistent phys<->DMA conversions on PowerPC.

## Risks
Correctness relies entirely on `dma_offset` being initialized properly for the device. A stale or wrong offset will shift every DMA mapping.

## Test/build signals
Build signals are direct DMA code compiling against these helpers. Runtime confidence comes from successful DMA transfers and symmetric phys/DMA conversions.
