# Research: sources/linux/drivers/iommu/iommu-sva.c

## Purpose
Implements generic Shared Virtual Addressing helpers for binding a process `mm_struct` to a device PASID, managing per-mm SVA domains, handling I/O page faults by faulting CPU page tables, and broadcasting KVA invalidations to active SVA mms.

## Important APIs/Data Structures
Exports `iommu_sva_bind_device()`, `iommu_sva_unbind_device()`, `iommu_sva_get_pasid()`, `mm_pasid_drop()`, and `iommu_sva_invalidate_kva_range()`. Key state includes `iommu_sva_lock`, `iommu_sva_present`, global `iommu_sva_mms`, `struct iommu_mm_data`, and `struct iommu_sva`.

## Control Flow
Bind locks globally, allocates or reuses `mm->iommu_mm` and a global PASID, reuses an existing attach handle if one matches the mm, otherwise allocates a handle, tries existing SVA domains for the mm, or allocates a new driver SVA domain and attaches it to the device PASID. Unbind decrements handle refs, detaches device PASID, drops/free domains when users reach zero, and updates global mm tracking. IOPF handling queues work per fault group; the worker walks group faults, checks VMA permissions, calls `handle_mm_fault()`, sends a group response, and frees the group.

## Dependencies
Depends on generic IOMMU attach/PASID APIs, mmu notifier helpers, Linux mm fault handling, global PASID allocator, architecture page-table DMA compatibility checks, and private helpers from `iommu-priv.h`.

## Integration Points
Driver-specific SVA domains are allocated through `ops->domain_alloc_sva`. Intel SVM is one consumer. IOPF groups come from `io-pgfault.c`; responses flow back through the low-level IOMMU driver's `page_response`.

## Risks
Global locking serializes SVA bind/unbind and mm list updates. PASID reuse requires `mm_pasid_drop()` at mm teardown. The fault handler handles remote faults under `mmap_read_lock()` and returns invalid on missing VMA, permission mismatch, or mm lifetime failure. Device drivers must stop DMA/fault generation before unbind.

## Test/Build Signals
Runtime signals include successful repeated binds sharing handles, correct PASID from `iommu_sva_get_pasid()`, page faults resolved through `handle_mm_fault()`, invalid responses on access errors, and KVA invalidation reaching active SVA mms.
