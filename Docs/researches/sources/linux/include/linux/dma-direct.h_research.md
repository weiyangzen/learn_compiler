# Research: sources/linux/include/linux/dma-direct.h

## Purpose
This header declares and partially implements direct DMA address translation and allocation helpers for devices that can DMA to physical memory with optional bus-range offsets.

## Important APIs/Data Structures
`struct bus_dma_region` describes CPU physical start, DMA bus start, size, and offset. Inline helpers translate physical to DMA addresses and back, compute min/max DMA ranges, apply encryption-bit handling, and test `dma_capable()`. External APIs include `dma_direct_alloc()`, `dma_direct_free()`, page allocation/free, supported-mask checks, and required-mask calculation.

## Control Flow
Mapping code translates CPU physical addresses through a device's DMA range map, checks whether the resulting DMA address and size fit the device mask, and allocates/free coherent or page-backed memory through direct DMA helpers.

## Dependencies
It depends on `struct device`, DMA masks, memory encryption hooks, SWIOTLB decisions, and architecture-specific direct mapping behavior.

## Integration Points
This is used by the generic DMA mapping layer and architecture DMA setup when no IOMMU-backed ops are needed or when direct mapping is selected.

## Risks
Range-map translation must be exact; off-by-one range sizes can make devices DMA outside their aperture. Confidential-computing encryption handling must match memory sharing state.

## Test/Build Signals
Signals include DMA mask tests, devices with and without `dma_range_map`, encrypted guest DMA tests, SWIOTLB fallback behavior, and allocation/free leak checks.
