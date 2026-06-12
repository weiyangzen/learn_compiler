# Research: sources/linux/drivers/iommu/iommufd/iommufd_private.h

## Purpose

`iommufd_private.h` is the internal contract for the iommufd driver. It defines the central context, object, IOAS, page-table, hardware page-table, device, access, event queue, fault, vIOMMU, vdevice, HW queue, and selftest interfaces shared by the implementation files in this subsystem.

## Important APIs/Data Structures

- `struct iommufd_ctx` holds the file context, object xarray, group xarray, destroy waitqueue, IOAS creation lock, mmap maple tree, software MSI state, accounting mode, no-IOMMU flag, and VFIO compatibility IOAS pointer.
- `struct io_pagetable` stores domain and access xarrays, IOVA area/allowed/reserved interval trees, large-page policy, and IOVA alignment. Its locking order is documented as `domains_rwsem -> iova_rwsem -> pages::mutex`.
- `struct iommufd_ucmd` wraps ioctl execution state and tracks a `new_obj` for automatic finalization/abort by `main.c`.
- Object helpers include `iommufd_get_object()`, `iommufd_put_object()`, `iommufd_object_remove()`, `iommufd_object_destroy_user()`, and allocation macros for plain and ioctl-owned objects.
- `struct iommufd_ioas`, `struct iommufd_hw_pagetable`, `struct iommufd_hwpt_paging`, and `struct iommufd_hwpt_nested` model IOAS-backed and nested IOMMU domains.
- `struct iommufd_device` represents a bound external device, while `struct iommufd_group` tracks the IOMMU group, PASID attachments, and MSI reservations.
- `struct iommufd_access` models in-kernel access to IOAS memory and provides internal create/attach/detach helpers.
- `struct iommufd_eventq`, `struct iommufd_fault`, `struct iommufd_veventq`, and `struct iommufd_vevent` define event delivery queues for page faults and vIOMMU events.
- The CONFIG_IOMMUFD_TEST block declares the selftest entry points and provides no-op stubs when test support is disabled.

## Control Flow

Most source files include this header to share type definitions and object access helpers. Ioctl handlers use `iommufd_ucmd_respond()` for structured responses, `iommufd_get_*()` wrappers for typed object lookup, and put helpers to release references. Object creation either uses explicit finalize/abort or the `_ucmd` allocator path that lets `main.c` finalize on successful ioctl return and abort on failure.

Inline helpers also enforce subsystem conventions: object references increment both `users` and `wait_cnt`, `iommufd_hw_pagetable_put()` auto-destroys kernel-owned paging HWPTs, and vIOMMU event insertion updates sequence numbers under the event queue lock.

## Dependencies

The header depends on Linux IOMMU, xarray, maple tree, rwsem, uaccess, IOVA bitmap, UAPI iommufd definitions, and internal IOMMU private helpers. It declares functions implemented across the requested files and neighboring iommufd modules such as device, hw_pagetable, event queue, driver, and io_pagetable code.

## Integration Points

This is the integration hub for all listed files. `ioas.c` implements the IOAS prototypes; `main.c` implements object lifecycle and ioctl dispatch; `pages.c` backs `io_pagetable` page movement; `vfio_compat.c` uses `iommufd_ctx::vfio_ioas`; `viommu.c` consumes the vIOMMU and HW queue declarations; `selftest.c` uses the test hooks; and `iova_bitmap.c` provides the exported bitmap helpers included here.

## Risks

Because this header encodes locking, refcount, and object-type contracts, small changes can ripple across the driver. The highest-risk areas are `users`/`wait_cnt` ordering, auto-domain destruction behavior, typed `container_of()` wrappers that assume a successful object lookup, and CONFIG-dependent selftest stubs that must preserve production behavior. Any new object type must be coordinated with the operations table in `main.c`.

## Test/Build Signals

Build failures in this header usually appear across many iommufd files. Useful signals include allmodconfig-style coverage for CONFIG combinations (`IOMMUFD`, `IOMMUFD_TEST`, `IRQ_MSI_IOMMU`, VFIO-related options), lockdep for documented lock ordering, and selftests that exercise object destruction, access replacement, fault queues, vIOMMU events, and PASID attachment.
