# Research: sources/linux/include/linux/dma-mapping.h

## Purpose
This header defines the primary driver-facing DMA mapping API for coherent allocation, streaming mappings, scatter-gather mappings, synchronization, DMA masks, and non-contiguous allocations.

## Important APIs/Data Structures
It defines DMA attributes such as weak ordering, write-combine, no kernel mapping, skip CPU sync, force contiguous, MMIO, require coherent, and confidential-computing shared mappings. `struct dma_iova_state` tracks IOVA API mappings. APIs include `dma_map_page_attrs()`, `dma_map_single_attrs()`, sg mapping, resource mapping, coherent allocation, managed allocation, mmap helpers, mask setters, sync helpers, noncontiguous allocation, and IOVA link/unlink helpers.

## Control Flow
Drivers set DMA masks, allocate coherent memory or map existing memory before device access, check `dma_mapping_error()`, synchronize for CPU or device on non-coherent systems, and unmap/free after completion. Config-disabled stubs return errors or no-ops.

## Dependencies
It depends on devices, pages, scatterlists, DMA directions, cacheline rules, IOMMU DMA, DMA API debug, SWIOTLB-related behavior, and architecture DMA hooks.

## Integration Points
This is the main contract used by virtually all DMA-capable drivers. It sits above `dma-map-ops.h` and `dma-direct.h`, and below dma-buf and subsystem-specific buffer managers.

## Risks
Mapping vmalloc memory through single mapping is rejected. Wrong direction, missing unmap, bad mask setup, or skipped cache sync can corrupt data. Attribute combinations such as MMIO, coherent requirement, and confidential-computing shared memory need careful platform support.

## Test/Build Signals
Signals include DMA API debug warnings, streaming map/unmap tests, sg mapping tests, non-coherent sync tests, coherent allocation/mmap tests, IOVA allocation under IOMMU, and builds with `CONFIG_HAS_DMA` disabled.
