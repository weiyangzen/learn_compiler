# Research: sources/linux/drivers/iommu/iommu-debug-pagealloc.c

## Purpose
Implements an optional IOMMU page-allocation sanitizer that tracks physical pages mapped through IOMMU domains and warns when pages are freed while still IOMMU-mapped.

## Important APIs/Data Structures
Defines `struct iommu_debug_metadata` with an atomic refcount, `page_iommu_debug_ops`, static key `iommu_debug_initialized`, and functions `__iommu_debug_map()`, `__iommu_debug_unmap_begin()`, `__iommu_debug_unmap_end()`, `__iommu_debug_check_unmapped()`, and `iommu_debug_init()`.

## Control Flow
An early parameter `iommu.debug_pagealloc` sets `needed`, causing page extension storage to be reserved. Init enables the static key. Map increments per-IOMMU-page refcounts over the mapped PA range. Unmap begin decrements refcounts by translating IOVA to PA first; unmap end re-increments any tail range if unmap partially failed. Check-unmapped scans pages and dumps page owner data when a nonzero refcount remains.

## Dependencies
Depends on page extension infrastructure, page owner, generic IOMMU API, static keys via `iommu-priv.h`, overflow checks, and domain `pgsize_bitmap`.

## Integration Points
Inline wrappers in `iommu-priv.h` call these functions only when `CONFIG_IOMMU_DEBUG_PAGEALLOC` and the static key are active. Intended to instrument generic map/unmap/free paths.

## Risks
Uses the smallest IOMMU page size for accounting, so unusual mixed page-size domains rely on consistent map/unmap accounting. `iommu_debug_page_count()` assumes `page_ext_get()` succeeds. It adds overhead and is explicitly for debugging.

## Test/Build Signals
Build gated by `CONFIG_IOMMU_DEBUG_PAGEALLOC`. Runtime signal is boot parameter activation, init warning, refcount warnings on leaks, and page-owner dumps for leaked pages.
