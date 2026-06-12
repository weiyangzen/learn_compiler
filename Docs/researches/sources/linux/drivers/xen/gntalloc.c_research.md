# Research: sources/linux/drivers/xen/gntalloc.c

## Purpose
This file implements `/dev/xen/gntalloc`, allowing userspace to allocate kernel pages, create grant references for another domain, mmap the pages locally, and later tear them down.

## Important APIs and Data Structures
`struct gntalloc_gref` records one allocated page, grant reference, file offset, use count, and optional unmap notification. `struct gntalloc_file_private_data` tracks one opener's grants and next file offset. `struct gntalloc_vma_private_data` tracks mmap references. Ioctls implement grant allocation, deallocation, and unmap notification setup. A global `limit` module parameter bounds total allocated grants.

## Control Flow
`gntalloc_ioctl_alloc()` reserves capacity, assigns file offsets, allocates pages, and calls `gnttab_grant_foreign_access()` for the target domain. `mmap()` finds contiguous grants by offset and inserts pages into the VMA, increasing use counts. Deallocation and file/VMA close drop local references; when a grant has no local users, `__del_gref()` clears optional notify bytes, sends optional event-channel notifications, and ends or defers foreign access through the grant-table layer.

## Dependencies
The driver depends on grant-table APIs, Xen page-to-GFN helpers, event-channel notify/refcount helpers, Linux miscdevice registration, VM operations, page allocation, highmem mapping for byte clearing, and userspace copy helpers.

## Integration Points
Remote domains consume the returned grant references through Xen grant mapping, often via `gntdev` or backend drivers. Event-channel notifications integrate with `events_base.c`. Grant lifecycle and deferred cleanup are delegated to `grant-table.c`.

## Risks
Xen cannot forcibly revoke a grant that a remote domain is still using, so memory can remain deferred and counts toward the global limit. Userspace must pair allocation, mmap, munmap, and deallocation/close correctly. Unmap notifications require valid event-channel references. The source subset shows a duplicated `if (gref->users == 0)` line, which is a build/style risk if present in the compiled file.

## Test and Build Signals
Build signals include `CONFIG_XEN` and grant-table headers. Runtime signals include `/dev/xen/gntalloc` registration, successful `IOCTL_GNTALLOC_ALLOC_GREF` returning grant IDs and offsets, shared mmap insertion, deallocation after munmap, notification byte/event behavior, and enforcement of the `limit` parameter.
