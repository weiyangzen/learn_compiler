# Research: sources/linux/fs/fat/cache.c

## Purpose
`cache.c` implements per-inode FAT cluster-chain lookup caching and block mapping helpers. Its main job is to translate a file-relative cluster or sector into the corresponding on-disk cluster/block while avoiding repeated linear FAT-chain walks.

## Important APIs/Data Structures
- `struct fat_cache` stores an LRU entry: file cluster, disk cluster, and contiguous run length.
- `struct fat_cache_id` is a temporary lookup/update record with a cache generation id.
- `fat_cache_init()` / `fat_cache_destroy()` manage the slab cache for `struct fat_cache`.
- `fat_cache_inval_inode()` clears an inode's cache and bumps `cache_valid_id`.
- `fat_get_cluster()` walks the FAT chain to resolve file cluster `cluster` into `fclus`/`dclus`.
- `fat_get_mapped_cluster()` and `fat_bmap()` convert filesystem sectors to physical sectors.

## Control Flow
`fat_get_cluster()` starts from the inode start cluster, checks validity, then tries `fat_cache_lookup()`. On a miss, it initializes a dummy cache record and reads FAT entries with `fat_ent_read()` until the target file cluster or EOF is reached. Contiguous disk clusters extend the pending cache record; discontinuities restart it. Successful or EOF-ending walks add the record with `fat_cache_add()`.

`fat_bmap()` handles the fixed root directory case for FAT12/FAT16 directly. Otherwise it checks EOF bounds using either file size or `mmu_private`, then delegates to `fat_get_mapped_cluster()`.

## Dependencies
This file depends on `fat.h` for `MSDOS_I`, `MSDOS_SB`, `fat_valid_entry()`, `fat_clus_to_blknr()`, and FAT entry APIs. It uses Linux list/spinlock/slab primitives, buffer-independent FAT entry reads from `fatent.c`, and error reporting from `misc.c`.

## Integration Points
The address-space path in `inode.c` calls `fat_bmap()` via `fat_get_block()`. Directory scanning in `dir.c` uses `fat_bmap()` to map directory offsets. Truncation and freeing paths call `fat_cache_inval_inode()` before changing cluster chains.

## Risks
Cluster-chain loops, invalid start clusters, and free entries inside chains are detected as filesystem errors. Cache entries are protected by `cache_lru_lock`, but stale lookup records are possible across invalidation, so `cache_valid_id` is checked before insertion. The FAT12/FAT16 root directory special case bypasses cluster-chain logic and must remain aligned with superblock geometry.

## Test/Build Signals
There are no direct tests in this file. Signals come from FAT KUnit coverage for shared timestamp/checksum helpers, filesystem mount/write/read behavior, and error paths that report via `fat_fs_error_ratelimit()`. Build coverage requires FAT core because `fat_bmap()` and `fat_get_cluster()` are exported through `fat.h`.
