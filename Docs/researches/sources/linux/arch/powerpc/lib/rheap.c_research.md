# Research: sources/linux/arch/powerpc/lib/rheap.c

## Purpose
This file implements a "remote heap": an allocator for address ranges whose metadata is stored separately from the managed memory itself. That makes it suitable for regions with unusual cacheability or endianness.

## Important APIs/Data Structures
The major APIs are `rh_create`, `rh_destroy`, `rh_init`, `rh_attach_region`, `rh_detach_region`, `rh_alloc_align`, `rh_alloc`, `rh_alloc_fixed`, `rh_free`, `rh_get_stats`, `rh_set_owner`, `rh_dump`, and `rh_dump_blk`. The important data structures are `rh_info_t`, `rh_block_t`, the `empty_list` / `free_list` / `taken_list`, and the static-allocation flags `RHIF_STATIC_INFO` and `RHIF_STATIC_BLOCK`.

## Control Flow
Metadata growth happens in `grow()` and `assure_empty()`, which resize the block array and fix up embedded list pointers. Region attachment aligns and coalesces free blocks; detachment splits a free block when necessary. Allocation scans the free list, may create front/back fragments, moves the chosen block to the taken list, and records an owner string. Freeing removes a taken block and reattaches it to the free list with adjacent-block coalescing. Stats and dump helpers linearly walk the lists.

## Dependencies
It depends on slab allocation, Linux list manipulation, generic error-pointer conventions, and type declarations from `asm/rheap.h`.

## Integration Points
The makefile builds this object only when `CONFIG_PPC_LIB_RHEAP` is enabled. It is a generic allocator utility that can be used by architecture or platform code needing metadata-separated region management.

## Risks
The allocator is not synchronized; callers must provide their own locking. It also uses linear scans for all operations and a fixed 32-entry temporary buffer in `rh_dump`, so it prioritizes simplicity over scale.

## Test/Build Signals
The file exports nearly every API as GPL-only, showing expected reuse. Build inclusion is explicit behind `CONFIG_PPC_LIB_RHEAP`, but there is no local selftest in this directory.
