# Research: sources/linux/include/linux/iommu-dma.h

## Purpose
This header declares DMA API operations implemented through IOMMU-backed physical memory mappings. It provides the bridge between generic DMA mapping operations and the IOMMU DMA implementation.

## Important APIs/Data Structures
`use_dma_iommu(struct device *dev)` reports whether a device uses IOMMU DMA when `CONFIG_IOMMU_DMA` is enabled, otherwise false. Declared functions include physical map/unmap, scatter-gather map/unmap, coherent allocation/free, mmap and sgtable helpers, merge and mapping size queries, noncontiguous allocation/vmap/mmap/free helpers, and sync operations for CPU/device ownership.

## Control Flow
DMA callers map physical or scatterlist memory through `iommu_dma_map_phys()` or `iommu_dma_map_sg()`, use the returned DMA address in the device, synchronize as needed, and unmap/free through the paired helpers. Noncontiguous allocation returns an `sg_table`, can be vmapped with `iommu_dma_vmap_noncontiguous()`, and is unmapped with `vunmap()` through the macro.

## Dependencies
The header includes `linux/dma-direction.h` and references `struct device`, scatterlists, VMAs, sg tables, GFP flags, DMA attributes, and DMA address types. Behavior depends on `CONFIG_IOMMU_DMA`.

## Integration Points
Generic DMA mapping code and architecture DMA ops use these declarations to route device DMA through an IOMMU domain. The functions integrate with memory management for allocation and mmap, and with cache maintenance through sync helpers.

## Risks
Map/unmap direction, size, and attributes must match exactly. Calling code must honor `use_dma_iommu()` and device capability expectations. Noncontiguous memory requires correct sgtable lifetime management, and sync calls are essential for non-coherent devices.

## Test/Build Signals
Build with `CONFIG_IOMMU_DMA` enabled and disabled. Runtime tests should cover single-page, multi-page, SG, noncontiguous, mmap, cache sync, and mapping-size-limit behavior for devices attached to IOMMU DMA domains.
