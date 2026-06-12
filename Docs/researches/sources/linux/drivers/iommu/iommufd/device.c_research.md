# Research: sources/linux/drivers/iommu/iommufd/device.c

## Purpose
This file implements IOMMUFD physical-device binding, group tracking, device attachment to hardware page tables, PASID-aware attach/replace/detach, reserved-IOVA enforcement, software MSI setup, access objects for CPU access to IOAS memory, and hardware capability reporting.

## Important APIs and Data Structures
- `struct iommufd_group`: context-local wrapper around `struct iommu_group`, with refcount, lock, PASID attachment xarray, and software-MSI state.
- `struct iommufd_attach`: per-PASID attachment state containing a HWPT and attached device xarray.
- Device exports: `iommufd_device_bind()`, `iommufd_device_unbind()`, `iommufd_device_attach()`, `iommufd_device_replace()`, `iommufd_device_detach()`, `iommufd_device_to_ictx()`, `iommufd_device_to_id()`.
- Access exports: `iommufd_access_create()`, `iommufd_access_destroy()`, `iommufd_access_attach()`, `iommufd_access_replace()`, `iommufd_access_detach()`, `iommufd_access_pin_pages()`, `iommufd_access_unpin_pages()`, `iommufd_access_rw()`.
- `allow_unsafe_interrupts`: module parameter allowing bind despite non-isolated MSI windows.

## Control Flow
Binding obtains or creates an `iommufd_group`, validates cache coherency and MSI isolation, claims DMA ownership through the IOMMU core, allocates an IOMMUFD device object, and finalizes it. Attach paths resolve a user-supplied IOAS or HWPT. IOAS inputs use automatic HWPT selection or allocation; explicit HWPT inputs attach directly. Group attachment is done once per group/PASID, while every device gets recorded so reserved regions are still enforced per device.

Replace paths validate the existing attachment, install reserved IOVA constraints for the new paging HWPT, call IOMMU core replace helpers, move refcounts from old HWPT to new HWPT, and remove old reserved regions when changing IOAS. Detach removes the device from the per-PASID xarray, detaches the group/PASID when the last device leaves, auto-responds outstanding faults, removes reserved IOVA, and drops HWPT references.

Access objects attach to an IOAS, register with the I/O page table, and allow drivers to pin pages or copy data through IOVA ranges. Pinning walks contiguous `iopt_area` ranges, validates alignment and read/write permission, and balances with unpinning.

## Dependencies
The file depends on the IOMMU core APIs from `iommu.c`, PCI ATS/PASID helpers, IOMMUFD object infrastructure from `iommufd_private.h`, IO page table helpers from `io_pagetable.h`, fault/event helpers from `eventq.c`, and HWPT allocation/destruction from `hw_pagetable.c`. Software MSI support is conditional on `CONFIG_IRQ_MSI_IOMMU`.

## Integration Points
External drivers use the exported IOMMUFD namespace functions to bind devices and create access objects. The file calls IOMMU core attach-handle APIs (`iommu_attach_group_handle()`, `iommu_replace_group_handle()`, `iommu_attach_device_pasid()`, `iommu_replace_device_pasid()`), reserved-region APIs, DMA ownership APIs, and hardware capability callbacks. It also coordinates with vIOMMU/vdevice teardown by tombstoning associated virtual devices during physical-device destruction.

## Risks
The main risks are lifetime and locking bugs around `igroup->lock`, object refcounts, and per-PASID xarrays. Attaching only once per group while recording each device makes reserved-region cleanup subtle. PASID compatibility rules prevent unsafe mixing of PASID-capable and non-PASID HWPTs. MSI isolation override is an explicit security weakness. Access unmap callbacks must not deadlock with object destruction because unmap notification waits for users to release pins.

## Test and Build Signals
Build signals include exported namespace resolution for IOMMUFD users and optional MSI code under `CONFIG_IRQ_MSI_IOMMU`. Runtime/selftest signals include successful bind/unbind, attach/replace/detach to IOAS and HWPT IDs, reserved IOVA rejection, PASID attach behavior, fault auto-response on detach, access pin/unpin and read/write operations, and `IOMMU_GET_HW_INFO` returning driver data and capabilities.
