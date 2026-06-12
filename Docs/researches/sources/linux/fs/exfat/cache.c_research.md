# Research: sources/linux/fs/exfat/cache.c

## Purpose

`cache.c` caches file-cluster to disk-cluster mappings for FAT-chain files. It reduces repeated FAT traversal by keeping a small per-inode LRU of contiguous extents.

## Important APIs/data structures

- Public APIs: `exfat_cache_init()`, `exfat_cache_shutdown()`, `exfat_cache_inval_inode()`, and `exfat_get_cluster()`.
- `struct exfat_cache` stores `fcluster`, `dcluster`, and `nr_contig` for one contiguous extent.
- `struct exfat_cache_id` is a temporary lookup/build descriptor carrying a cache generation id.
- `struct exfat_inode_info` contributes `cache_lru`, `cache_lru_lock`, `nr_caches`, `cache_valid_id`, and `start_clu`.
- `EXFAT_MAX_CACHE` limits each inode to 16 cached extents.

## Control flow

Module/filesystem initialization creates the `exfat_cache` slab. `exfat_get_cluster()` starts from the inode start cluster, consults the per-inode LRU through `exfat_cache_lookup()`, traverses FAT entries with `exfat_ent_get()` until the requested logical cluster and contiguous range are known, and records new or extended cache ranges with `exfat_cache_add()`. Cache additions merge matching ranges or reuse the LRU tail when the cache is full. Invalidation frees all entries and bumps `cache_valid_id` so stale in-flight additions are ignored.

## Dependencies

This file depends on slab allocation, list primitives, spinlocks, buffer heads, `exfat_ent_get()`, `exfat_fs_error()`, `EXFAT_I()`, and cluster constants from `exfat_raw.h`.

## Integration points

`inode.c` calls `exfat_get_cluster()` from `exfat_map_cluster()` for FAT-chain block mapping. `file.c`, `inode.c`, and truncation paths call `exfat_cache_inval_inode()` when chains change. ExFAT init/exit code outside this work item owns `exfat_cache_init()` and `exfat_cache_shutdown()`.

## Risks

The cache mirrors mutable FAT chains, so invalidation on truncate, free, or allocation-mode conversion is essential. Incorrect generation handling can publish stale extents after invalidation. FAT corruption can surface as EOF/free/bad clusters while traversing. The LRU lock must protect list and counter updates without sleeping allocation under the spinlock.

## Test/build signals

Build signals are slab/list/buffer-head symbol resolution. Runtime signals include sequential reads over fragmented files, truncation followed by reread, allocation-mode conversion from no-FAT-chain to FAT-chain, and injected FAT corruption causing `-EIO` rather than stale mapping reuse.
