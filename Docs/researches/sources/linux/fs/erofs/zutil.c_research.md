# Research: sources/linux/fs/erofs/zutil.c

## Purpose

This file provides shared utilities for compressed EROFS: per-CPU global decompression buffers, a reserved temporary page pool, page-pool allocation/release helpers, and the global shrinker that reclaims cached compressed pclusters across mounted superblocks.

## Important APIs/Data Structures

- `struct z_erofs_gbuf` stores one global buffer: spinlock, vmap pointer, backing page array, and page count.
- `z_erofs_gbufpool` is the pool of global buffers indexed by CPU modulo `z_erofs_gbuf_count`; `z_erofs_rsvbuf` optionally stores reserved emergency pages.
- `z_erofs_get_gbuf()` and `z_erofs_put_gbuf()` acquire and release a global decompression buffer while migration is disabled.
- `z_erofs_gbuf_growsize()` grows all global buffers to a requested page count and vmaps them.
- `__erofs_allocpage()` and `erofs_release_pages()` allocate from a caller page pool, the reserved pool, or the page allocator, then return pages back to the reserved pool when possible.
- `erofs_shrinker_register()` and `erofs_shrinker_unregister()` add/remove mounted superblocks from the global shrink list.
- `erofs_init_shrinker()` installs `erofs_shrink_count()` and `erofs_shrink_scan()` as the kernel shrinker callbacks.

## Control Flow

- `z_erofs_gbuf_init()` determines the global buffer count from module parameter or possible CPUs, allocates the buffer array, optionally prepares the reserved buffer, and initializes locks.
- When a decompressor needs a global buffer, `z_erofs_get_gbuf()` disables migration, locks the current CPU's buffer, and verifies it has enough pages.
- If a larger buffer is required, `z_erofs_gbuf_growsize()` serializes resize, allocates missing pages for every buffer, vmaps the new page arrays, swaps them under each buffer lock, and frees old vmaps.
- Temporary page allocation first consumes a caller-provided page pool, then optionally a reserved global page, then `alloc_page()`.
- Superblock registration initializes `sbi->umount_mutex` and appends `sbi->list` to the global list.
- The shrinker counts global reclaimable pclusters via `erofs_global_shrink_cnt`, then scans mounted superblocks fairly, try-locking each `umount_mutex` and calling `z_erofs_shrink_scan()`.
- Unregistration drains all managed pslots for the superblock before removing it from the global list.

## Dependencies

- `zdata.c` owns `z_erofs_shrink_scan()` and updates `erofs_global_shrink_cnt` as pclusters become reclaimable or are freed.
- Kernel memory-management APIs: shrinkers, page allocation, bulk page allocation, vmap/vunmap, spinlocks, mutexes, migration control, and list manipulation.
- Module parameters `global_buffers` and `reserved_pages` influence buffer count and reserved page capacity.

## Integration Points

- `super.c` initializes and exits the shrinker around the compressed subsystem and registers/unregisters each mounted superblock.
- Decompressor implementations can use global buffers through this file's get/put/grow APIs.
- `zdata.c` uses the page-pool helpers for bvec pages, compressed input pages, and decompression bounce pages.
- Sysfs `drop_caches` can drive `z_erofs_shrink_scan()` for a specific superblock, while this file's shrinker drives global memory pressure reclaim.

## Risks

- `z_erofs_get_gbuf()` relies on migration staying disabled until `z_erofs_put_gbuf()`; mismatched calls would unlock the wrong CPU-indexed buffer or leave migration disabled.
- Buffer resizing swaps vmapped memory while other users may hold per-buffer locks; all pointer replacement must happen under the buffer lock.
- Reserved-page accounting is protected by the reserved buffer lock, but callers must preserve single-reference page assumptions.
- Shrinker list traversal deliberately moves scanned superblocks to the tail for fairness. Incorrect locking around `erofs_sb_list_lock` and `umount_mutex` can race with unmount.
- `erofs_shrinker_unregister()` loops until `managed_pslots` is empty; if pcluster refs never drop, unmount can stall.

## Test/Build Signals

- Build signal: compressed EROFS builds should resolve the cross-file shrink and page-pool symbols.
- Runtime signal: memory pressure should invoke the `erofs-shrinker` and reduce reclaimable compressed pclusters without corrupting active reads.
- Stress tests should combine concurrent compressed reads, sysfs cache drops, memory reclaim, and unmount.
- Module-parameter tests should cover default buffer count, explicit `global_buffers`, and nonzero `reserved_pages`.
