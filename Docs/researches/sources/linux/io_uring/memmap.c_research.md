# Research: sources/linux/io_uring/memmap.c

## Purpose
This file implements memory-region creation, pinning, freeing, and mmap support for io_uring shared regions: SQ/CQ rings, SQEs, provided-buffer rings, parameter regions, and zero-copy receive regions.

## Important APIs/Data Structures
Key APIs are `io_pin_pages()`, `io_create_region()`, `io_free_region()`, `io_uring_mmap()`, `io_uring_get_unmapped_area()`, and NOMMU variants. The main data structure is `io_mapped_region`; local flags track vmap ownership, user-provided pinned pages, and single-reference compound allocations.

## Control Flow
`io_create_region()` validates a `io_uring_region_desc`, accounts pages, either pins user pages or allocates kernel pages, and creates a kernel mapping via direct page address or `vmap()`. Mmap lookup decodes the requested offset into a region, rejects unset or user-provided regions, and maps kernel-owned pages into userspace. MMU builds use `vm_insert_pages()` and architecture-specific unmapped-area selection; NOMMU builds pin page refs for the VMA lifetime.

## Dependencies
It depends on `memmap.h`, `kbuf.h` for provided-buffer ring lookup, `rsrc.h` for memory accounting, and `zcrx.h` for zero-copy receive region lookup. It uses `pin_user_pages_fast()`, page allocation, vmap/vunmap, release/unpin helpers, VM flags, and architecture cache aliasing rules.

## Integration Points
`io_uring.c` uses `io_create_region()` for ring and SQE memory and calls `io_uring_mmap()` through file operations. `kbuf.c` uses the same region abstraction for mapped provided-buffer rings. Zero-copy receive and parameter-region code publish additional mmap-visible regions.

## Risks
Long-term page pins, memory accounting, and aliasing constraints are correctness and security sensitive. Failure paths must call `io_free_region()` after partial allocation or pinning. User-provided regions must not be remapped through io_uring mmap. Offset decoding must remain synchronized with UAPI mmap constants.

## Test/Build Signals
Signals include successful setup mmap of SQ/CQ/SQE regions, provided-buffer ring mmap, NO_MMAP setup using user regions, SHM_COLOUR alignment failures, NOMMU mapping behavior, memory-accounting errors, and cleanup without leaked pins or pages.
