# Research: sources/linux/fs/ntfs/malloc.h

## Purpose

`malloc.h` provides NTFS-specific memory allocation wrappers that allocate at page granularity and avoid filesystem recursion by defaulting to `GFP_NOFS`. It centralizes small-versus-large allocation behavior and pairs allocation with `kvfree()`.

## Important APIs/Data Structures

- `__ntfs_malloc(unsigned long size, gfp_t gfp_mask)` is the internal allocator:
  - For `size <= PAGE_SIZE`, it allocates one full page with `kmalloc(PAGE_SIZE, gfp_mask & ~__GFP_HIGHMEM)`.
  - For larger sizes, it uses `__vmalloc(size, gfp_mask)` if the requested page count is less than `totalram_pages()`.
  - It returns `NULL` if the allocation is too large or cannot be satisfied.
- `ntfs_malloc_nofs(size)` wraps `__ntfs_malloc()` with `GFP_NOFS | __GFP_HIGHMEM`.
- `ntfs_malloc_nofs_nofail(size)` adds `__GFP_NOFAIL` for callers that cannot handle allocation failure.
- `ntfs_free(void *addr)` frees either kmalloc or vmalloc memory through `kvfree()`.

## Control Flow

1. Callers request allocation through `ntfs_malloc_nofs()` or `ntfs_malloc_nofs_nofail()`.
2. `__ntfs_malloc()` rejects zero-size small allocations through `BUG_ON(!size)`.
3. Small allocations are rounded up behaviorally by allocating a full page from `kmalloc()`.
4. Larger allocations are routed to vmalloc when the request is below total RAM pages.
5. Callers release memory with `ntfs_free()`, which delegates to `kvfree()`.

## Dependencies

- Includes `<linux/vmalloc.h>`, `<linux/slab.h>`, and `<linux/highmem.h>`.
- Uses `PAGE_SIZE`, `PAGE_SHIFT`, `kmalloc()`, `__vmalloc()`, `totalram_pages()`, `kvfree()`, `BUG_ON()`, and GFP flags.

## Integration Points

- NTFS code that needs page-granular buffers can use this wrapper instead of open-coding kmalloc/vmalloc selection.
- `GFP_NOFS` makes the helpers suitable for filesystem metadata paths where reclaim reentry into filesystem code is unsafe.
- The `kvfree()` free path allows callers not to care whether storage came from kmalloc or vmalloc.

## Risks

- Small allocations always consume a full page, which is simple but can waste memory for tiny buffers.
- `ntfs_malloc_nofs_nofail()` documentation says allocation is guaranteed but also says it may return `NULL`; callers should still be audited for failure handling.
- `BUG_ON(!size)` makes zero-size small allocations fatal rather than returning `NULL`.
- Large allocations use `__vmalloc(size, gfp_mask)` without explicit page-size rounding in the call; vmalloc handles page granularity internally, but callers should not assume physically contiguous memory.
- `__GFP_HIGHMEM` is stripped for kmalloc because kmalloc memory must be directly addressable.

## Test/Build Signals

- Compile coverage should catch allocator API signature changes.
- Runtime tests should exercise small allocations, vmalloc-sized allocations, nofail call sites, zero-size misuse in debug/fault-injection environments, and freeing both kmalloc and vmalloc results through `ntfs_free()`.
- Memory-failure injection can verify callers of `ntfs_malloc_nofs()` handle `NULL` correctly.
