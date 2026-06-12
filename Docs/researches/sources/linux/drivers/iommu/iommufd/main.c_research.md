# Research: sources/linux/drivers/iommu/iommufd/main.c

## Purpose

`main.c` is the iommufd module entry point and core object/ioctl manager. It registers `/dev/iommu`, optionally provides `/dev/vfio/vfio` compatibility, creates per-file contexts, dispatches iommufd ioctls, manages object IDs and lifetimes, supports mmap of pre-allocated MMIO windows, and exports context-reference helpers to other kernel drivers.

## Important APIs/Data Structures

- `struct iommufd_object_ops` maps each object type to optional file offset, pre-destroy, destroy, and abort callbacks.
- `_iommufd_object_alloc()` reserves an xarray ID with `XA_ZERO_ENTRY` and initializes `users` and `wait_cnt`.
- `_iommufd_object_alloc_ucmd()` ties a newly allocated object to the current ioctl so `iommufd_fops_ioctl()` can finalize or abort automatically.
- `iommufd_object_finalize()`, `iommufd_object_abort()`, `iommufd_object_abort_and_destroy()`, and `iommufd_object_remove()` implement object publication and destruction.
- `iommufd_fops_open()` initializes `struct iommufd_ctx`; `iommufd_fops_release()` tears down the object graph depth-first by repeatedly destroying leaf objects.
- `union ucmd_buffer`, `struct iommufd_ioctl_op`, and `iommufd_ioctl_ops[]` define ioctl sizing, minimum accepted size, command number, and execute function.
- `iommufd_fops_mmap()` validates a maple-tree registered `struct iommufd_mmap` and maps MMIO PFNs into userspace.
- `iommufd_ctx_get()`, `iommufd_ctx_from_file()`, `iommufd_ctx_from_fd()`, and `iommufd_ctx_put()` are exported for external driver integration.

## Control Flow

Open allocates and initializes `iommufd_ctx`, defaulting to VFIO rlimit accounting if the VFIO compatibility miscdevice is opened. Ioctl dispatch first checks the iommufd command range; non-iommufd commands fall through to `iommufd_vfio_ioctl()`. For native commands, it reads the user-provided size, validates the operation table entry, copies the user structure with `copy_struct_from_user()`, runs the handler, then finalizes or aborts any `ucmd.new_obj`.

Object creation is two-phase: reserve an ID before initialization, publish the pointer only after errors are no longer possible, and use abort paths to destroy unpublished objects. Destruction removes from the xarray only when the object has no users, optionally waits for transient `wait_cnt` holders, then calls the type-specific destroy callback.

## Dependencies

This file depends on Linux miscdevice, file, mmap, xarray, maple tree, module, and UAPI ioctl infrastructure. It routes to all major iommufd subsystems through prototypes in `iommufd_private.h`, including IOAS, devices/HWPTs, faults/events, vIOMMU, VFIO compatibility, and selftests.

## Integration Points

The object ops table connects every iommufd object type to its implementation destructor, including IOAS, devices, HWPT paging/nested, access, fault, vIOMMU, vdevice, veventq, HW queue, and selftest objects. The miscdevice registration exposes the user ABI. Exported context helpers let external device drivers bind to an iommufd file descriptor. `iommufd_global_device()` supplies a dummy device for dmabuf attachment paths.

## Risks

The highest risks are object lifetime races, especially around the distinction between `users` and `wait_cnt`, aborting file-backed objects that require synchronous `fput`, and release-time graph destruction if refcounts are unbalanced. Ioctl size validation must remain synchronized with UAPI struct growth. mmap relies on exact maple-tree offsets and reference acquisition; stale or mismatched mappings must fail rather than remap arbitrary PFNs.

## Test/Build Signals

Build signals include successful module compilation with `CONFIG_IOMMUFD`, optional `CONFIG_IOMMUFD_VFIO_CONTAINER`, and optional `CONFIG_IOMMUFD_TEST`. Runtime signals include opening/closing `/dev/iommu`, native ioctl coverage, VFIO compatibility ioctl fallback, object destruction under concurrent users, mmap tests for vIOMMU selftest windows, and lockdep/refcount warnings during selftests.
