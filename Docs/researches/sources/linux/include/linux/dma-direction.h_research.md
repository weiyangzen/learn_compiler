# Research: sources/linux/include/linux/dma-direction.h

## Purpose
This header defines the standard DMA transfer direction enumeration used throughout the DMA API.

## Important APIs/Data Structures
`enum dma_data_direction` has `DMA_BIDIRECTIONAL`, `DMA_TO_DEVICE`, `DMA_FROM_DEVICE`, and `DMA_NONE`. `valid_dma_direction()` accepts all directions except `DMA_NONE`.

## Control Flow
Callers pass a direction to map, unmap, sync, and dma-buf operations. The DMA layer uses it to choose cache maintenance and ownership transitions between CPU and device.

## Dependencies
The header is standalone apart from normal C enum support.

## Integration Points
It is included by DMA mapping, dma-buf, scatterlist, and many device drivers that perform DMA.

## Risks
Using `DMA_NONE` for real mappings is invalid. Choosing the wrong direction can leave stale CPU data visible to a device or stale device data visible to the CPU.

## Test/Build Signals
Signals include compile coverage of mapping APIs, DMA API debug checks for invalid directions, and coherency tests for to-device, from-device, and bidirectional mappings.
