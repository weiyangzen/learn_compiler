# Research: sources/linux/fs/exfat/fatent.c

## Purpose

`fatent.c` manages exFAT FAT entries and cluster chains. It reads and writes FAT cells, mirrors FAT updates to a second FAT when present, builds contiguous chains, allocates and frees clusters in coordination with the allocation bitmap, zeroes clusters, readaheads FAT/metadata sectors, and counts cluster chains.

## Important APIs/data structures

- Public APIs: `exfat_ent_get()`, `exfat_ent_set()`, `exfat_blk_readahead()`, `exfat_chain_cont_cluster()`, `exfat_free_cluster()`, `exfat_find_last_cluster()`, `exfat_zeroed_cluster()`, `exfat_alloc_cluster()`, and `exfat_count_num_clusters()`.
- Internal helpers: `__exfat_ent_get()`, `__exfat_ent_set()`, `exfat_mirror_bh()`, `exfat_end_bh()`, `__exfat_free_cluster()`, and `exfat_discard_cluster()`.
- Important data structures are `struct exfat_chain`, `struct exfat_sb_info`, `struct exfat_inode_info`, buffer heads, and FAT/bitmap offset macros.

## Control flow

FAT reads/writes locate the sector and offset for a cluster entry, reuse cached buffer heads when possible, and validate content through `exfat_ent_get()`. Allocation begins with free-space checks, locks `bitmap_lock`, finds free bitmap bits from a hint, sets bitmap bits, optionally writes FAT EOF/link entries, converts no-FAT-chain allocations to FAT-chain when contiguity breaks, and rolls back through `__exfat_free_cluster()` on error. Freeing clears bitmap bits for either contiguous no-FAT-chain ranges or linked FAT chains, optionally discards contiguous physical ranges, and updates `used_clusters`. Chain helpers find last cluster, count clusters, and synthesize FAT links for contiguous ranges.

## Dependencies

This file depends on buffer heads, block-device discard/flush behavior, allocation bitmap APIs from `balloc.c`, misc buffer-update helpers, cluster conversion macros, and exFAT error logging.

## Integration points

`inode.c` uses allocation and FAT traversal for block mapping and truncation. `namei.c` uses allocation for directory growth and new directories. `dir.c`, `balloc.c`, and `nls.c` use cluster walking while scanning metadata directories. `file.c` truncation and fallocate paths flow into these cluster APIs.

## Risks

Bitmap and FAT must remain consistent; partial failure can leak clusters or leave directory entries pointing to freed clusters. No-FAT-chain optimization depends on physical contiguity and accurate `flags`. FAT loops are detected defensively in counting/freeing paths but still indicate corruption. Mirroring to FAT2 can fail separately from FAT1. Discard is best-effort and disables itself on unsupported devices.

## Test/build signals

Tests should cover contiguous and fragmented file growth, truncation, directory allocation, ENOSPC rollback, FAT2 mirroring, discard-enabled frees, looped FAT chains, and invalid/free/bad FAT entry detection. Build signals require buffer-head and block discard APIs.
