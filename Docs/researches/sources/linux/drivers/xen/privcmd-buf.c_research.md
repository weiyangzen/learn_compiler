# Research: sources/linux/drivers/xen/privcmd-buf.c

## Purpose
This file implements the `/dev/xen/hypercall` buffer mmap support used by the Xen privcmd subsystem to provide shared, page-backed hypercall buffers to userspace.

## Important APIs and Data Structures
`struct privcmd_buf_private` is the per-file state containing a lock and list of VMAs. `struct privcmd_buf_vma_private` stores the owning file state, user count, page count, and flexible array of allocated pages. The exported objects are `xen_privcmdbuf_fops` and `xen_privcmdbuf_dev`.

## Control Flow
Open allocates per-file state. `mmap()` requires `VM_SHARED`, allocates a VMA-private object and zeroed pages, sets `VM_IO | VM_DONTEXPAND`, installs VM operations, links the VMA into the file list, and maps the pages into userspace with `vm_map_pages_zero()`. VMA open/close adjust users; the last close frees pages and list state. File release frees any remaining VMA records.

## Dependencies
The file depends on Linux miscdevice/file operations, MM/VMA APIs, page allocation, flexible allocation helpers, and the local `privcmd.h` declaration environment.

## Integration Points
The exported file operations and miscdevice are consumed by the broader Xen privcmd driver. Userspace opens `/dev/xen/hypercall` to obtain memory suitable for hypercall argument buffers.

## Risks
Mappings must be shared; private mappings are rejected. Faults on unmapped pages return `VM_FAULT_SIGBUS`, so all valid pages must be installed during mmap. Release frees all list entries regardless of open VMAs, guarded by per-file user counts. Partial allocation or mapping failure must free pages already allocated.

## Test and Build Signals
Build signals include successful export of `xen_privcmdbuf_fops` and miscdevice definition. Runtime signals include `/dev/xen/hypercall` registration by the parent privcmd code, successful shared mmap of requested pages, SIGBUS on invalid faults, clean munmap/close without page leaks, and `-EINVAL` for non-shared mappings.
