# Research: sources/linux/include/linux/iommu.h

## Purpose
This header defines the generic Linux IOMMU core API: domains, groups, devices, mapping permissions, reserved regions, I/O page faults, dirty tracking, PASID/SVA support, and driver operation tables. It is the principal integration contract between IOMMU drivers, DMA code, VFIO/iommufd, PCI, and device core code.

## Important APIs/Data Structures
Permission flags include `IOMMU_READ`, `IOMMU_WRITE`, `IOMMU_CACHE`, `IOMMU_NOEXEC`, `IOMMU_MMIO`, and `IOMMU_PRIV`. `struct iommu_domain` stores type, cookie type, ops, dirty ops, owner, page sizes, geometry, fault handler, and domain-specific cookie union. Domain types include blocked, identity, unmanaged, DMA, DMA_FQ, SVA, platform, and nested. `struct iommu_ops` describes driver-level capabilities, domain allocation, probe/release, grouping, reserved regions, page responses, vIOMMU setup, and default domains. `struct iommu_domain_ops` provides attach, PASID attach, map/unmap, TLB sync, cache invalidation, translation, coherency, quirks, and free hooks.

## Control Flow
Drivers register an `iommu_device` with ops, probe devices, form groups, allocate domains, attach devices or PASIDs, map/unmap IOVAs, and synchronize IOTLB state through gather helpers. Page fault flows package events in `iopf_group` and respond with `iommu_page_response`. User data helpers safely copy versioned iommufd UAPI structures from or to userspace. Dirty tracking records dirty ranges and optionally accumulates a flush gather.

## Dependencies
The header depends on scatterlists, device core, errno/ERR_PTR helpers, OF handles, IOVA bitmaps, and iommufd UAPI definitions. Large portions are conditional on `CONFIG_IOMMU_API`, with stubs returning `-ENODEV`, false, NULL, or no-op behavior when disabled. Other conditionals include MSI IOMMU, lockdep, debugfs, IOMMU DMA, MM PASID data, and IOPF.

## Integration Points
DMA API code, PCI reset and ATS handling, VFIO/iommufd, SVA, page request services, device probing, firmware translation, reserved memory management, debugfs, and MSI mapping all use this header. `io-pgtable.h` consumes IOMMU gather and dirty tracking types from it.

## Risks
Domain type flags are composable but semantically strict; attaching incompatible devices/domains can fail with multiple documented errno classes. Map/unmap users must sync TLB gathers correctly and respect page-size bitmaps. User-data copying enforces type and minimum length; misuse can break UAPI compatibility. Disabled-config stubs can hide missing functionality unless callers check errors.

## Test/Build Signals
Build coverage should include `CONFIG_IOMMU_API` on/off plus IOPF, IOMMUFD, DMA, debugfs, and MM PASID options. Runtime tests should cover domain allocation, group attach/detach, map/unmap/sg mapping, IOTLB gather merging and disjoint sync, reserved regions, SVA bind/unbind, PASID allocation, page fault response, dirty tracking, and disabled-stub fallback behavior.
