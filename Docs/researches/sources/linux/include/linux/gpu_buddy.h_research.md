# Research: sources/linux/include/linux/gpu_buddy.h

## Purpose
This header declares a GPU-oriented binary buddy allocator for managing GPU address or memory ranges with optional range, top-down, contiguous, and cleared-memory allocation policies.

## Important APIs/Data Structures
`struct gpu_buddy` tracks root blocks, free red-black trees by order and clear/dirty state, chunk size, total size, free space, and clear free space. `struct gpu_buddy_block` stores offset, state, clear bit, and order in a packed header, plus tree links, parent/children, user `private` data, and list ownership while allocated. Flags select range allocation, top-down search, contiguous requirement, clear preference, cleared free, and trim disable.

## Control Flow
Users initialize with `gpu_buddy_init()`, allocate blocks into a list with `gpu_buddy_alloc_blocks()`, optionally trim with `gpu_buddy_block_trim()`, free individual blocks or lists, reset clear state, and finally call `gpu_buddy_fini()`. Inline helpers decode block offset, order, state, clear status, and size.

## Dependencies
The allocator depends on Linux bitops, lists, slabs, scheduler helpers, and red-black tree APIs. Locking is explicitly left to users.

## Integration Points
GPU memory managers can use this allocator for VRAM, aperture, or virtual address space allocation where power-of-two block splitting and merging are useful.

## Risks
Callers must serialize operations. Header bit packing assumes order-zero is at least 4 KiB and offset fits the mask. Clear/dirty accounting must be maintained through correct free flags, or callers may skip needed clearing.

## Test/Build Signals
Build signals include allocator implementation and GPU driver users. Runtime signals include allocation/free accounting, merge and split behavior, range-constrained allocations, contiguous failure with `-ENOSPC`, and correct clear tree preference.
