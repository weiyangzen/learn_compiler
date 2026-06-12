# Research: sources/linux/drivers/iommu/intel/nested.c

## Purpose
Provides Intel VT-d nested translation domains, where a user-managed stage-1 page table is nested over a kernel-owned stage-2 paging domain for iommufd and PASID-capable devices.

## Important APIs/Data Structures
The public allocator is `intel_iommu_domain_alloc_nested()`. Domain operations are `intel_nested_domain_ops` with `.attach_dev`, `.set_dev_pasid`, `.free`, and `.cache_invalidate_user`. It uses `struct dmar_domain` fields such as `s1_cfg`, `s2_domain`, `s2_link`, `dev_pasids`, `cache_tags`, and `iommu_array`.

## Control Flow
Allocation validates nested hardware support, user data type, parent domain suitability, and then copies `IOMMU_HWPT_DATA_VTD_S1` into `domain->s1_cfg`. RID attachment blocks translation, checks stage-2 compatibility, attaches the domain to the IOMMU, assigns cache tags, enables IOPF for the domain, and programs PASID `IOMMU_NO_PASID` with `intel_pasid_setup_nested()`. PASID attachment validates PASID support, refuses copied contexts and real DMA subdevices, adds a device/PASID record, swaps IOPF ownership, programs the nested PASID entry, and removes the old domain's PASID record.

## Dependencies
Relies on Intel PASID programming in `pasid.c`, stage-2 domain compatibility and attachment helpers from Intel IOMMU core, generic user data copy helpers, iopf integration, PCI ATS state, and cache-tag invalidation helpers.

## Integration Points
Nested domains are exposed through generic `iommu_domain_ops` and are consumed by device RID attach and `set_dev_pasid` paths. User invalidations call `cache_tag_flush_range()` based on `IOMMU_HWPT_INVALIDATE_DATA_VTD_S1` entries.

## Risks
Stage-1 settings are user supplied, so address width and flags must be validated later in PASID setup. IOPF replacement and dev-PASID list updates must unwind consistently. Freeing removes the domain from its parent `s1_domains` list and assumes no devices remain attached.

## Test/Build Signals
Build depends on Intel scalable mode, nested translation support, and iommufd-style user data definitions. Runtime signals are successful nested domain allocation, PASID binding, user invalidation processing, and IOPF routing for nested faults.
