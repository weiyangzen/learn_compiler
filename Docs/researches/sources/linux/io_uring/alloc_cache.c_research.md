# Research: sources/linux/io_uring/alloc_cache.c

## Purpose
`alloc_cache.c` implements a small per-context object cache used by io_uring paths that frequently allocate and free same-sized objects.

## Important APIs/Data Structures
The file implements `io_alloc_cache_init()`, `io_alloc_cache_free()`, and `io_cache_alloc_new()` for `struct io_alloc_cache`. The cache stores an array of object pointers, maximum cached count, element size, and bytes to clear on allocation.

## Control Flow
Initialization allocates a pointer array and fills cache metadata. Allocation first falls back here only when the inline cache get path misses, allocating `elem_size` bytes and clearing `init_clear` bytes. Freeing drains cached entries through `io_alloc_cache_get()` and calls a supplied destructor before freeing the pointer array.

## Dependencies
It depends on `kvmalloc_array()`, `kvfree()`, `kmalloc()`, `memset()`, and inline helpers from `alloc_cache.h`.

## Integration Points
`futex.c` uses this cache for `struct io_futex_data`. Other io_uring internals can use the same generic helper for fixed-size per-context allocations.

## Risks
The initialization function returns `true` on failure and `false` on success, which is easy to misuse. The caller-provided free callback must match the allocation type. `init_clear` must not exceed `elem_size`.

## Test/Build Signals
Build coverage of users such as futex cache initialization validates linkage. Runtime memory debugging and KASAN are important signals for poison/unpoison behavior mediated by the inline helpers.
