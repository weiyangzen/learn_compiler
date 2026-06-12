# Research: sources/linux/drivers/vfio/vfio_iommu_spapr_tce.c

## Purpose
This file implements the legacy VFIO IOMMU backend for POWER sPAPR TCE. It maps userspace memory into TCE tables, supports v1 and v2 sPAPR TCE APIs, manages dynamic DMA windows, and exposes EEH operations through VFIO container ioctls.

## Important APIs/data structures
`struct tce_container` is the central object: it holds a mutex, enabled/v2 flags, default-window state, locked page accounting, owning `mm_struct`, TCE table pointers, attached group list, and preregistered memory list. `struct tce_iommu_group` tracks attached `iommu_group`s. `struct tce_iommu_prereg` tracks v2 preregistered userspace memory. The backend registers `struct vfio_iommu_driver_ops tce_iommu_driver_ops` with open, release, ioctl, attach_group, and detach_group callbacks.

## Control flow
Open validates the requested IOMMU type (`VFIO_SPAPR_TCE_IOMMU` or `VFIO_SPAPR_TCE_v2_IOMMU`) and initializes a container. Attach takes ownership of the POWER `iommu_table_group`, enforces v2 dynamic-window support, rejects duplicate or incompatible groups, and records default-window pending state. Ioctls provide extension checks, DMA window info, map/unmap, memory preregistration, v1 enable/disable, EEH PE operations, and v2 dynamic TCE create/remove. Map creates a default window if needed, validates alignment against the TCE table page size, pins/translates pages, writes TCE entries, and flushes the table. Unmap clears TCEs and unpins pages.

## Dependencies
The file depends on VFIO internal IOMMU driver registration, POWER `asm/iommu.h`, `asm/tce.h`, EEH APIs, `mm_iommu_*` preregistration APIs, page pinning, and VFIO UAPI structures shared with type1 DMA map/unmap ioctls.

## Integration points
VFIO container code calls this backend through `vfio_iommu_driver_ops`. POWER IOMMU group data supplies `struct iommu_table_group` operations for ownership, table creation, and release. Userspace interacts through VFIO sPAPR TCE ioctls and EEH PE ioctls. The module registers itself during init with `vfio_register_iommu_driver()`.

## Risks
The backend is security-sensitive because it pins userspace pages and programs DMA translation tables. It enforces one-userspace-mm ownership and validates page containment to avoid granting access to larger compound pages than intended. Dynamic window creation/removal must balance table ownership and default window state. v1 and v2 semantics differ, and unsupported flags or alignment errors must fail cleanly.

## Test/build signals
Build requires POWER-specific IOMMU/TCE headers and VFIO container support. Runtime signals include `VFIO_CHECK_EXTENSION` reporting sPAPR TCE support, successful attach of compatible POWER IOMMU groups, valid `VFIO_IOMMU_SPAPR_TCE_GET_INFO`, successful map/unmap with TCE flushes, v2 create/remove dynamic window behavior, and EEH operations returning platform results.
