# Research: sources/linux/drivers/staging/media/atomisp/pci/ia_css_mmu.h

## Purpose
This public header declares CSS MMU cache invalidation support for host page-table changes.

## Important APIs/Data Structures
The API is `ia_css_mmu_invalidate_cache(void)`, which invalidates the CSS MMU internal TLB.

## Control Flow
The header has no local flow. Callers update CSS page tables, then invoke the invalidation function so the hardware stops using stale translations.

## Dependencies
There are no included headers beyond the include guard, keeping this declaration lightweight.

## Integration Points
Memory allocation, mapping, and page-table update paths use this API before CSS firmware or hardware accesses new or changed buffers.

## Risks
Failure to call the invalidation after page-table updates can cause memory corruption or stale buffer reads. Calling it at the wrong power state may depend on implementation-side hardware access rules.

## Test/Build Signals
Build only validates symbol availability. Runtime signals are stable buffer DMA after allocation/free churn and absence of CSS MMU translation faults.
