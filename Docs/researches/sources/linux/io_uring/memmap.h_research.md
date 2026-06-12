# Research: sources/linux/io_uring/memmap.h

## Purpose
This header defines the internal mmap offsets and memory-region helper API for io_uring shared memory.

## Important APIs/Data Structures
It declares `io_pin_pages()`, `io_uring_mmap()`, `io_uring_get_unmapped_area()`, `io_free_region()`, `io_create_region()`, and NOMMU capability helpers. Inline helpers expose `io_region_get_ptr()`, `io_region_is_set()`, `io_region_publish()`, and `io_region_size()`. Constants define parameter and zero-copy receive mmap offset namespaces.

## Control Flow
Callers create a region from a `io_uring_region_desc`, access the kernel pointer through `io_region_get_ptr()`, optionally publish it under `mmap_lock`, and eventually free it with `io_free_region()`. VFS mmap callbacks use the declared mmap helpers.

## Dependencies
The header assumes `io_mapped_region`, `io_ring_ctx`, `user_struct`, `file`, and `vm_area_struct` definitions from kernel/io_uring type headers.

## Integration Points
It is shared by core ring setup, provided-buffer ring registration, parameter-region code, and zero-copy receive mmap support.

## Risks
`io_region_publish()` copies region state under `mmap_lock`; callers must not use it on live destination regions without owning the lifecycle. Offset constants are ABI-facing and must not collide with existing mmap spaces.

## Test/Build Signals
Build signals include MMU/NOMMU conditional callback compilation. Runtime signals include mmap offset validation, region size accounting, user-provided region rejection for mmap, and successful publish/lookup of auxiliary regions.
