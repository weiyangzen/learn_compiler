# Research: sources/linux/drivers/infiniband/sw/rxe/rxe_mmap.c

## Purpose
`rxe_mmap.c` manages RXE user mmap metadata and maps vmalloc-backed CQ/QP/SRQ queue buffers into userspace.

## Important APIs/Data Structures
Public functions are `rxe_mmap_release`, `rxe_mmap`, and `rxe_create_mmap_info`. Key structures include `struct rxe_mmap_info`, `struct mminfo`, `struct ib_ucontext`, `struct vm_area_struct`, and RXE device pending mmap list/offset locks.

## Control Flow
Creation allocates mmap info, page-aligns size, assigns a SHMLBA-aligned offset under `mmap_offset_lock`, stores the ucontext and backing object, initializes a kref, and returns metadata to the caller for later pending-list insertion. `rxe_mmap` searches the device pending list for matching context and offset, rejects oversized mappings, removes the entry from pending, remaps the vmalloc object with `remap_vmalloc_range`, sets VMA operations/private data, and takes a VMA reference. VMA open/close increments/decrements the kref; final release removes any pending list entry, frees the vmalloc object, and frees metadata.

## Dependencies
The file depends on Linux mm/vmalloc/kref/list/spinlock APIs, RDMA uverbs ioctl context access, RXE queue/mmap structures, and `remap_vmalloc_range`.

## Integration Points
CQ and queue creation code uses `rxe_create_mmap_info` and adds entries to `rxe->pending_mmaps`; userspace follows with mmap using the returned offset. Cleanup paths release mmap info when objects are destroyed or mappings close.

## Risks
Pending mmap lookup relies on unique offsets and matching contexts. Object ownership is tied to `ip->obj`, and final release calls `vfree`, so callers must only pass vmalloc-backed buffers whose lifetime is intentionally transferred/shared through this metadata. Size validation prevents oversized maps but not undersized ones, which are allowed.

## Test/Build Signals
Signals include user CQ/QP/SRQ mmap creation, mmap with wrong offset/context rejection, oversized mmap rejection, VMA open/close refcounting, object destruction while mapped, and leak-free module unload.
