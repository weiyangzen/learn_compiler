# Research: sources/linux/include/uapi/linux/iommufd.h

## Purpose
`iommufd.h` defines the user-space ABI for the IOMMU file-descriptor interface. It gives VMMs and device-management tools a structured ioctl protocol for allocating IO address spaces, mapping user memory into IOVA ranges, creating hardware page-table objects, handling IOMMU faults, and exposing virtual IOMMU facilities.

## Important APIs/Data Structures
The command namespace starts at `IOMMUFD_CMD_BASE` and is wrapped by `IOMMU_*` ioctl macros using `IOMMUFD_TYPE`. Every ioctl structure begins with a `size` field for extensible ABI negotiation. Core object-management structures are `iommu_destroy`, `iommu_ioas_alloc`, `iommu_ioas_map`, `iommu_ioas_map_file`, `iommu_ioas_copy`, and `iommu_ioas_unmap`. Hardware-facing APIs include `iommu_hwpt_alloc`, `iommu_hw_info`, dirty bitmap structures, invalidation records, page-fault structures, `iommu_fault_alloc`, `iommu_viommu_alloc`, `iommu_vdevice_alloc`, `iommu_veventq_alloc`, and `iommu_hw_queue_alloc`.

## Control Flow
A typical flow allocates an IOAS, optionally constrains allowed IOVAs, maps memory or memfd-backed ranges, attaches devices through integration code outside this header, and later unmaps or destroys objects by ID. Nested translation flows query hardware info, allocate a parent HWPT, allocate a nested HWPT or vIOMMU, issue invalidations after page-table changes, and consume fault or virtual event FDs when configured.

## Dependencies
The header depends only on `<linux/ioctl.h>` and `<linux/types.h>`, plus UAPI integer and aligned integer types. Architecture-specific semantics are described in data types for Intel VT-d, ARM SMMUv3, AMD IOMMU, and Tegra241 CMDQV, but the declarations remain plain UAPI C structures.

## Integration Points
This ABI integrates with VFIO compatibility through `IOMMU_VFIO_IOAS`, with VMM nested-translation setup through `IOMMU_HWPT_ALLOC` and `IOMMU_GET_HW_INFO`, and with event-driven user-space fault handling through fault queue and virtual event queue FDs. Device binding and attachment are not declared here but are implied by `dev_id`, `hwpt_id`, `ioas_id`, and virtual device IDs.

## Risks
ABI callers must zero unknown structure tails and reserved fields or risk `E2BIG`, `EINVAL`, or `EOPNOTSUPP`. Mapping alignment, exact unmap-range matching, IOVA narrowing after device attach/detach, PASID support, dirty tracking capabilities, and architecture-specific invalidation formats are all correctness risks. vIOMMU queue ordering and lost-event reporting require careful user-space sequencing.

## Test/Build Signals
Compile-time coverage should verify ioctl numbers and structure layouts from userspace. Runtime signals include successful IOAS allocation, map/unmap round trips, `IOMMU_IOAS_IOVA_RANGES` resizing behavior, hardware-info buffer length negotiation, dirty bitmap reads, invalidation feature probes with zero entries, and fault/event FD read/write handling.
