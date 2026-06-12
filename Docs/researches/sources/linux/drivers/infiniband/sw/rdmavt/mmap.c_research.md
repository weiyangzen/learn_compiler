# Research: sources/linux/drivers/infiniband/sw/rdmavt/mmap.c

## Purpose
This file implements rdmavt mmap bookkeeping for vmalloc-backed user-visible objects such as completion queues. It assigns fake page offsets, tracks pending mappings, maps objects into user VMAs, and releases objects when mappings close.

## Important APIs/Data Structures
Public functions are `rvt_mmap_init()`, `rvt_release_mmap_info()`, `rvt_mmap()`, `rvt_create_mmap_info()`, and `rvt_update_mmap_info()`. Constants are `MMAP_RESERVED` and `MMAP_OFFSET_START`. Core data is `struct rvt_mmap_info` with offset, size, context, object pointer, pending list, and kref.

## Control Flow
Initialization sets up pending lists, locks, and the starting dynamic offset. `rvt_create_mmap_info()` allocates info, assigns a page-sized offset token, records the creating user context and object, and initializes the kref. `rvt_mmap()` delegates reserved offsets to a low-level driver mmap callback; otherwise it searches pending mappings for matching context/offset, checks size, removes the pending entry, remaps vmalloc pages, installs VMA ops, and takes a reference. VMA open/close adjust the kref, and release removes from pending, vfree's the object, and frees the info. Update assigns a new offset and object/size for resized mappings.

## Dependencies
It depends on Linux mm/vmalloc APIs, RDMA uverbs context plumbing, and rdmavt device locks/callbacks.

## Integration Points
`rvt_create_cq()` and `rvt_resize_cq()` use this file to expose user CQ memory. Low-level drivers can handle reserved mmap offsets through `driver_f.mmap`.

## Risks
Offsets are synthetic and increment by one page regardless of object size; uniqueness depends on monotonic offset state. Only the creator context may map an object. Release unconditionally removes `pending_mmaps`, so list initialization and removal state must remain valid.

## Test/Build Signals
Signals include user CQ mmap success, rejection of wrong context/offset/oversized mapping, correct remap after CQ resize, and object freeing after VMA close and CQ destroy.
