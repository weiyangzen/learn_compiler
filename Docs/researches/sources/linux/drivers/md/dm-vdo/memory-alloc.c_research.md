# Research: sources/linux/drivers/md/dm-vdo/memory-alloc.c

## Purpose
`memory-alloc.c` centralizes VDO/UDS memory allocation, deallocation, string duplication, reallocation, allocation-thread registration, and memory usage accounting. It chooses between `kmalloc` and `vmalloc`, zeroes allocations, applies NOIO restrictions for unregistered threads, and reports leaks on module exit.

## Important APIs and Data Structures
- Public APIs: `vdo_allocate_memory()`, `vdo_allocate_memory_nowait()`, `vdo_free()`, `vdo_reallocate_memory()`, `vdo_duplicate_string()`, `vdo_memory_init()`, `vdo_memory_exit()`, allocation-thread register/unregister functions, `vdo_get_memory_stats()`, and `vdo_report_memory_usage()`.
- `allocating_threads` registry marks threads allowed to allocate without memalloc NOIO protection.
- `struct vmalloc_block_info` tracks vmalloc allocations in a linked list so byte accounting can be reversed.
- `memory_stats` tracks kmalloc/vmalloc block counts, bytes, peak bytes, and the vmalloc list under a spinlock.

## Control Flow
- `vdo_allocate_memory()` validates output pointer, returns NULL for zero size, optionally enters `memalloc_noio_save()`, then uses `kmalloc` for `size <= PAGE_SIZE` with sub-page alignment or `__vmalloc` otherwise.
- Large allocations allocate tracking metadata first, retry vmalloc briefly, account page-aligned size, and log failure duration on error.
- `vdo_free()` detects vmalloc addresses, removes accounting, and calls `vfree()` or `kfree()` as appropriate.
- Reallocation allocates a new buffer, copies the smaller old/new size, frees the old pointer, and zero-fill is inherited from allocation.
- Module init initializes spinlock and thread registry; exit asserts all tracked bytes are returned.

## Dependencies
- Kernel allocation APIs: `kmalloc`, `kfree`, `ksize`, `__vmalloc`, `vfree`, `is_vmalloc_addr`, `memalloc_noio_save/restore`, `jiffies`, and spinlocks.
- VDO utilities: `logger`, `permassert`, and `thread-registry`.

## Integration Points
- Macros in `memory-alloc.h` route most VDO allocations here, so memory accounting covers most module-owned dynamic memory.
- Other subsystems use `vdo_forget()` with free/destroy calls to prevent accidental reuse of invalidated pointers.
- Statistics feed message stats through `vdo_get_memory_stats()`.

## Risks
- Accounting only works for memory allocated through this wrapper; indirect kernel allocations are not counted.
- `remove_vmalloc_block()` calls `vdo_free()` on the tracking node after releasing the spinlock; recursion is intentional but requires the tracking node itself to be kmalloc-backed.
- Allocation context registration matters: unregistered threads are forced into NOIO allocation behavior to avoid storage recursion.
- Alignment is only used to choose vmalloc versus kmalloc; callers needing strict cache-line allocation should use the cache-aligned wrapper.

## Test/Build Signals
- Build depends on kernel memory-management APIs and thread registry support.
- Tests should cover kmalloc and vmalloc allocation/free accounting, zero-size allocation, allocation failure logging, nowait allocation, realloc grow/shrink/free-to-zero, duplicate string, allocation thread registry, and leak assertions at exit.
