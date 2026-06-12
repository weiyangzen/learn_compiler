# Research: sources/linux/drivers/iommu/iommufd/hw_pagetable.c

## Purpose
This file implements IOMMUFD hardware page table allocation and control. It creates paging and nested HWPT objects, connects paging HWPTs to IOAS page tables, configures fault and dirty tracking support, and routes userspace invalidation commands to IOMMU drivers or vIOMMU backends.

## Important APIs and Data Structures
- `struct iommufd_hwpt_paging`: paging HWPT with IOAS linkage, auto-domain state, nesting-parent flag, and cache-coherency state.
- `struct iommufd_hwpt_nested`: nested HWPT referencing a parent paging HWPT or vIOMMU.
- `iommufd_hwpt_paging_alloc()`: allocates an unmanaged paging domain for a device/IOAS.
- `iommufd_hwpt_alloc()`: ioctl entry for paging, nested, or vIOMMU-associated HWPT allocation.
- `iommufd_hwpt_set_dirty_tracking()` and `iommufd_hwpt_get_dirty_bitmap()`: dirty tracking controls.
- `iommufd_hwpt_invalidate()`: user-triggered cache invalidation for nested HWPT or vIOMMU.

## Control Flow
Paging allocation validates flags and device capabilities, allocates an IOMMUFD object, allocates an IOMMU domain through driver flag-aware or generic paging allocation, sets IOMMUFD cookie ownership, enforces cache coherency if required by the device, optionally performs immediate attach for drivers that cannot allocate a complete domain before attach, fills the domain from the IOAS through `iopt_table_add_domain()`, and links the HWPT to the IOAS list.

Nested allocation validates driver support and parent compatibility, allocates an `IOMMU_DOMAIN_NESTED` either through device ops or vIOMMU ops, and links it to its parent. The ioctl path resolves `pt_id` as IOAS, paging HWPT, or vIOMMU, creates the appropriate HWPT, optionally attaches a fault object and installs the IOPF handler, responds to userspace with the new ID, and finalizes or aborts.

## Dependencies
The file depends on IOMMU core domain allocation/free APIs, device capabilities, dirty ops, IOMMUFD object lookup/finalization helpers, `io_pagetable.c` for domain fill and dirty bitmap access, `eventq.c` for fault handlers, and vIOMMU ops for virtual nested domains.

## Integration Points
`device.c` calls paging allocation during automatic domain creation and attaches devices to resulting HWPTs. `io_pagetable.c` receives domains through `iopt_table_add_domain()` and removes them during HWPT destruction. `eventq.c` provides fault queues attached to HWPT domains. Userspace reaches these paths through `IOMMU_HWPT_ALLOC`, dirty tracking, dirty bitmap, and invalidate ioctls.

## Risks
The IOAS mutex must be held across paging HWPT allocation until object finalize or abort. Cache coherency must be decided before mapping IOAS contents because some IOMMUs encode coherency in PTEs. Immediate attach complicates failure unwind because the device may already be attached before domain filling. Fault and nested flags are mutually constrained, and parent/domain owner mismatches must be rejected to avoid invalid hardware programming.

## Test and Build Signals
Build signals include availability of domain allocation callbacks and dirty/invalidation UAPI structures. Runtime signals include successful HWPT allocation from IOAS, nested allocation from paging HWPT or vIOMMU, correct cleanup on abort, dirty tracking enable/disable and bitmap reads, IOPF delivery when a fault object is attached, and driver cache invalidation receiving the requested data array.
