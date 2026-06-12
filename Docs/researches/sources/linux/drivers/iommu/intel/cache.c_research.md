# Research: sources/linux/drivers/iommu/intel/cache.c

## Purpose
This file implements Intel VT-d cache-tag management and batched invalidation for domain IOTLBs, device TLBs, PASID IOTLBs, and nested-domain cache cases.

## Important APIs/Data Structures
Main public functions are `cache_tag_assign()`, `cache_tag_assign_domain()`, `cache_tag_unassign_domain()`, `cache_tag_flush_range()`, `cache_tag_flush_all()`, and `cache_tag_flush_range_np()`. Important data includes `struct cache_tag`, `domain->cache_tags`, `domain->cache_lock`, `domain->qi_batch`, tag types such as `CACHE_TAG_IOTLB`, `CACHE_TAG_DEVTLB`, `CACHE_TAG_NESTING_IOTLB`, and `CACHE_TAG_NESTING_DEVTLB`, and queued invalidation descriptors in `struct qi_batch`.

## Control Flow
Assign paths allocate or reuse cache tags per domain ID, IOMMU, device, PASID, and tag type, batching tags by IOMMU for efficient flushing. Domain assignment also creates device-TLB tags when ATS is enabled and creates parent-domain tags for nested domains. Flush paths compute PSI-aligned addresses, iterate tags under `cache_lock`, emit IOTLB/PIOTLB/device-TLB descriptors, flush batches when the IOMMU changes or the batch fills, and fall back to write-buffer flush or domain-selective invalidation when needed.

## Dependencies
It depends on Intel IOMMU internals from `iommu.h`, PASID declarations, tracepoints, VT-d queued invalidation helpers, device-domain private data, PCI identifiers, ATS metadata, and generic IOMMU dirty/cache semantics.

## Integration Points
Attach/detach paths call cache-tag assign/unassign when domains are associated with devices and PASIDs. Map/unmap paths call range/all/no-present flush helpers after changing page tables. Nested and SVA domains are routed to PASID-aware invalidation.

## Risks
Correctness depends on precise tag reuse and reference counts. PSI mask/address calculation must cover unaligned ranges without under-flushing. Device-TLB invalidation is skipped when translation is disabled per VT-d guidance, so callers must rely on that hardware state. Nested device TLBs are fully flushed because exact second-stage impact is hard to identify.

## Test/Build Signals
Build requires Intel IOMMU queued invalidation, trace, PASID, and cache-tag structure definitions. Runtime signals include trace events for assign/unassign/flush, successful ATS-aware invalidations, and no stale translation behavior during map/unmap, SVA, and nested-domain operations.
