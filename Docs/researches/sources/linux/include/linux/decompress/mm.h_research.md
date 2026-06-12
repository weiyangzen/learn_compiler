# Research: sources/linux/include/linux/decompress/mm.h

## Purpose
`mm.h` supplies allocation macros/functions for decompressor code in two environments: early/pre-boot static decompression and normal kernel ramdisk loading.

## Important APIs/data structures
When `STATIC` is defined, it declares simple bump-pointer `malloc()`/`free()` backed by `free_mem_ptr` and `free_mem_end_ptr`, plus `malloc_ptr` and `malloc_count`. `STATIC_RW_DATA` and `MALLOC_VISIBLE` allow architectures to control data and symbol visibility. `large_malloc()` and `large_free()` map to the same simple allocator.

When `STATIC` is not defined, it includes normal kernel headers and maps `malloc/free` to `kmalloc/kfree`, `large_malloc/large_free` to `vmalloc/vfree`, sets `INIT` to `__init`, and defines `STATIC`.

## Control flow
Early decompressor builds allocate from a linear free-memory region, align each allocation, count outstanding allocations, and reset the bump pointer when the count returns to zero. Normal builds use slab/vmalloc allocation through macros.

## Dependencies
The static path depends on boot-provided `free_mem_ptr` and optionally `free_mem_end_ptr`. The non-static path depends on kernel allocation, filesystem/string, vmalloc, and init headers.

## Integration points
This header is included by decompressor implementations so the same source can work in boot-time relocation-sensitive contexts and in normal kernel code paths such as initrd loading.

## Risks
The static allocator is simple and stack-like only by count; freeing out of order does not reclaim individual blocks. If `free_mem_end_ptr` is set and exceeded, allocation returns NULL after advancing state. Architecture visibility macros must be set correctly for pre-boot linking.

## Test/build signals
Build signals include decompressor compilation with and without `STATIC`. Runtime signals include early boot decompression succeeding within the free-memory window and normal initrd decompression using kmalloc/vmalloc paths without leaks.
