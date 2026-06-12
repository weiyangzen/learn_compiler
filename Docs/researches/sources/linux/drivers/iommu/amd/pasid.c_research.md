# Research: sources/linux/drivers/iommu/amd/pasid.c

## Purpose

This file implements AMD SVA/PASID domain operations. It binds process page tables to device PASID entries through AMD GCR3 tables, invalidates PASID translations through MMU notifiers, and removes PASID bindings during domain or mm teardown.

## Important APIs/Data Structures

- `amd_iommu_domain_alloc_sva()` allocates an AMD protection domain of type `IOMMU_DOMAIN_SVA` and registers an MMU notifier for the target `mm_struct`.
- `iommu_sva_set_dev_pasid()` installs an SVA domain on a device PASID by writing the process `mm->pgd` physical address into the device GCR3 table.
- `amd_iommu_remove_dev_pasid()` removes a PASID binding from the domain's device list and clears the corresponding GCR3 entry.
- `struct pdom_dev_data` links a device/PASID pair into the SVA protection domain.
- `sva_mn` supplies `arch_invalidate_secondary_tlbs` and `release` callbacks for page-table invalidation and mm teardown.
- `amd_sva_domain_ops` exposes `.set_dev_pasid` and `.free`.

## Control Flow

SVA domain allocation creates a normal AMD protection domain, assigns SVA ops/type, installs the notifier ops, and registers the notifier against the provided mm. Setting a device PASID rejects replacement of an old domain, rejects PASID zero and out-of-range PASIDs, verifies that the device's PASID/GCR3 table is enabled, allocates `pdom_dev_data`, writes the GCR3 entry with `amd_iommu_set_gcr3()`, and links the binding into the SVA domain list under the domain lock.

When the CPU mm invalidates a range, `sva_arch_invalidate_secondary_tlbs()` walks every device/PASID binding in the SVA domain and calls `amd_iommu_dev_flush_pasid_pages()`. When the mm is released, `sva_mn_release()` removes every binding and clears every GCR3 entry. Free unregisters the notifier if registered, then delegates domain teardown to `amd_iommu_domain_free()`.

## Dependencies

This file depends on Linux IOMMU and mm types plus AMD helpers in `amd_iommu.h`. It calls into `iommu.c` for GCR3 updates, PASID page flushes, domain allocation/freeing, and per-device private data access.

## Integration Points

`amd_iommu_ops.domain_alloc_sva` points at `amd_iommu_domain_alloc_sva()`. The device attach path in `iommu.c` initializes GCR3 tables and enables PCI PASID/ATS/PRI for SVA-capable domains before `.set_dev_pasid` can succeed. The blocked-domain PASID operation calls `amd_iommu_remove_dev_pasid()` to tear down PASID mappings.

## Risks

PASID zero is reserved for non-PASID traffic and is intentionally rejected here. The code assumes device GCR3 tables have already been initialized and PASID is enabled; otherwise `.set_dev_pasid` returns `-EINVAL`. MMU notifier release removes all bindings while DMA may still be active, so the GCR3 clear and PASID flush path must be reliable. The binding list is protected by the protection-domain lock and must stay consistent with GCR3 reference counts.

## Test/Build Signals

Useful build signals include successful compilation with AMD SVA/PASID support and visible `IOMMU_DOMAIN_SVA` operations. Runtime validation should cover SVA domain allocation, PASID attach rejection for invalid PASIDs or disabled PASID support, secondary TLB invalidation on CPU page-table invalidations, mm release clearing all PASID entries, and clean notifier unregister on domain free.
