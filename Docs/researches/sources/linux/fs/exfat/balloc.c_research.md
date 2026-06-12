# Research: sources/linux/fs/exfat/balloc.c

## Purpose

`balloc.c` manages the exFAT allocation bitmap. It loads the on-disk bitmap from the root directory, tests/sets/clears cluster allocation bits, finds free clusters, counts used clusters, and implements FITRIM discard over free cluster ranges.

## Important APIs/data structures

- Public APIs: `exfat_load_bitmap()`, `exfat_free_bitmap()`, `exfat_set_bitmap()`, `exfat_clear_bitmap()`, `exfat_test_bitmap()`, `exfat_find_free_bitmap()`, `exfat_count_used_clusters()`, and `exfat_trim_fs()`.
- `struct exfat_sb_info` fields used heavily include `map_clu`, `map_sectors`, `vol_amap`, `num_clusters`, `used_clusters`, `cluster_size_bits`, `sect_per_clus`, and `bitmap_lock`.
- Bitmap mapping macros from `exfat_fs.h` convert clusters to bitmap entries, sectors, bytes, and bits.
- The file uses endian-sized `__le_long` helpers so bitmap word scans match native word size while honoring little-endian on-disk layout.

## Control flow

`exfat_load_bitmap()` walks root-directory dentries until it finds the primary allocation bitmap entry, then `exfat_allocate_bitmap()` validates its size, allocates `vol_amap`, reads bitmap sectors with readahead, and verifies the bitmap's own occupied clusters are marked allocated. Runtime allocation code calls `exfat_find_free_bitmap()` to scan words from a hint cluster and wrap around to the first data cluster. Cluster allocation/free code in `fatent.c` calls `exfat_set_bitmap()` and `exfat_clear_bitmap()` under `bitmap_lock`. `exfat_trim_fs()` converts byte ranges to cluster ranges, finds contiguous free runs, issues block discards that meet `minlen`, and updates `range->len` with trimmed bytes.

## Dependencies

This file depends on buffer heads, block-device discard, kernel bitmap helpers, `exfat_get_dentry()`, `exfat_get_entry_type()`, `exfat_get_next_cluster()`, `exfat_blk_readahead()`, `exfat_cluster_to_sector()`, and `exfat_update_bh()`.

## Integration points

`fatent.c` uses these bitmap APIs for cluster allocation/free and used-cluster accounting. `file.c` exposes FITRIM through ioctl and delegates to `exfat_trim_fs()`. Mount setup calls `exfat_load_bitmap()` and teardown calls `exfat_free_bitmap()`.

## Risks

Bitmap corruption can lead to double allocation or failed frees. `exfat_clear_bitmap()` treats clearing an already clear bit as `-EIO`, which is useful for corruption detection but can abort cleanup paths. Word-sized scanning must avoid endian and last-word mistakes. FITRIM holds `bitmap_lock` while scanning and discarding, so long ranges can block allocation/free activity and must handle fatal signals.

## Test/build signals

Build depends on `BUFFER_HEAD` and block discard APIs. Functional signals include mounting images with valid/invalid bitmap sizes, allocating until ENOSPC, freeing and reallocating clusters, checking `used_clusters`, and issuing FITRIM on devices with and without discard support.
