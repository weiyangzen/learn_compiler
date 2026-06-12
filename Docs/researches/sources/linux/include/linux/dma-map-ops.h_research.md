# Research: sources/linux/include/linux/dma-map-ops.h

## Purpose
This header defines the low-level DMA mapping operations and architecture hooks that back the generic DMA API.

## Important APIs/Data Structures
`struct dma_map_ops` supplies alloc/free, mmap, get_sgtable, map/unmap page and sg, sync, resource mapping, cache support, merge boundary, and allocation-size methods. Helpers get/set device DMA ops, manage CMA and coherent memory pools, allocate common pages/remaps, test kmalloc DMA safety, choose coherent pgprot values, and expose architecture sync/setup hooks.

## Control Flow
Generic DMA APIs call through a device's `dma_map_ops` when present, otherwise use direct mapping paths. Early boot or bus setup can set ops and coherent state; allocation and mapping paths use common helpers, CMA, device coherent memory, global pools, or architecture-specific hooks.

## Dependencies
It depends on devices, scatterlists, memory zones, CMA, IOMMU state, cache maintenance, page remapping, and architecture configuration symbols.

## Integration Points
This is an internal integration layer between drivers using `dma-mapping.h`, architecture DMA implementations, IOMMU DMA, SWIOTLB, coherent pools, and DMA API debugging.

## Risks
Incorrect ops selection can bypass required IOMMU or cache maintenance. kmalloc safety checks and cacheline overlap rules matter for non-coherent DMA. Architecture stubs must match configured capabilities.

## Test/Build Signals
Signals include builds across architectures with and without DMA ops, CMA allocation paths, coherent pool behavior, DMA API debug mapping dumps, non-coherent sync tests, and device teardown through arch hooks.
