# Research: sources/linux/drivers/iommu/iommu-pages.h

## Purpose
Declares the IOMMU page allocation API, `struct ioptdesc` page overlay, list helpers, and architecture-specific incoherent page-table cache management helpers.

## Important APIs/Data Structures
Defines `struct ioptdesc`, conversion helpers `folio_ioptdesc()`, `ioptdesc_folio()`, `virt_to_ioptdesc()`, list helpers `iommu_pages_list_add()`, `iommu_pages_list_splice()`, `iommu_pages_list_empty()`, and allocation wrappers `iommu_alloc_pages_node_sz()` and `iommu_alloc_pages_sz()`.

## Control Flow
The header has inline control for list manipulation and cache flushing. On x86 it sets `IOMMU_PAGES_USE_DMA_API` to 0 and uses `clflush_cache_range()`; on other architectures it sets it to 1 and uses DMA sync/unmap helpers implemented in `iommu-pages.c`.

## Dependencies
Depends on `linux/iommu.h`, page/folio APIs through included headers, cacheflush on x86, and DMA mapping on non-x86.

## Integration Points
Included by generic io-pgtable backends and Intel IOMMU files to allocate page-table memory with consistent accounting and coherency semantics.

## Risks
The overlay onto `struct page` is fragile and must match `iommu-pages.c` static assertions. The documented parameters for `iommu_alloc_pages_sz()` mention `nid` even though the wrapper only accepts `gfp` and `size`. Architecture split means behavior differs significantly between x86 cache flushing and non-x86 DMA API paths.

## Test/Build Signals
Compile on x86 and non-x86 configurations to exercise both incoherent helper branches. Runtime signals are correct list free behavior and cache/DMA sync behavior for non-coherent walkers.
