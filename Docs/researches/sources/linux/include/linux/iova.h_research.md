# Research: sources/linux/include/linux/iova.h

## Purpose
This header defines IOVA allocation data structures and helpers for managing IOMMU virtual address ranges in page-frame units. It supports rbtree-backed allocation, per-domain granularity, and optional fast rcaches.

## Important APIs/Data Structures
`struct iova` embeds an rbtree node and inclusive `pfn_lo`/`pfn_hi` bounds. `struct iova_domain` stores the allocation rbtree lock, root, cached allocation nodes, granule, lower limit, 32-bit DMA limit, failed allocation size, anchor node, rcaches, and CPU hotplug linkage. Helpers include `iova_size()`, `iova_shift()`, `iova_mask()`, `iova_offset()`, `iova_align()`, `iova_align_down()`, `iova_dma_addr()`, and `iova_pfn()`.

## Control Flow
When `CONFIG_IOMMU_IOVA` is reachable, users initialize a domain, allocate or reserve ranges with `alloc_iova()`, `alloc_iova_fast()`, or `reserve_iova()`, look up ranges with `find_iova()`, and free with `free_iova()`, `free_iova_fast()`, or `__free_iova()`. Domain rcaches are initialized separately and released by `put_iova_domain()`. Disabled builds provide stubs returning NULL, 0, or `-ENOTSUPP`.

## Dependencies
The header depends on types, kernel helpers, rbtrees, and DMA mapping types. The real allocator declarations are gated by `IS_REACHABLE(CONFIG_IOMMU_IOVA)`.

## Integration Points
IOMMU DMA mapping code uses IOVA domains to allocate DMA-visible virtual addresses for devices. `iommu-dma.h` and broader IOMMU mapping paths rely on these ranges before programming page tables.

## Risks
Ranges are inclusive PFNs, so size calculations depend on `+ 1`. Granule must be a power-of-two-like value suitable for `__ffs()` and masking. 32-bit DMA constraints and cached failed allocation size affect allocation behavior. Callers must handle disabled stubs and allocation failures.

## Test/Build Signals
Build with `CONFIG_IOMMU_IOVA` reachable and disabled. Runtime tests should cover aligned and unaligned sizes, 32-bit limit allocation, reserve/find/free cycles, rcache fast allocation/free, domain teardown, and conversion between DMA addresses and PFNs.
