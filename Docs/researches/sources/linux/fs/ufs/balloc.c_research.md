# Research: sources/linux/fs/ufs/balloc.c

## Purpose
`balloc.c` implements UFS fragment and block allocation/freeing, cylinder-group bitmap searches, fragment extension, block relocation for growing tails, and cluster accounting.

## Important APIs/Data Structures
- `ufs_free_fragments()` frees partial-block fragments.
- `ufs_free_blocks()` frees whole blocks, possibly spanning cylinder groups.
- `ufs_new_fragments()` allocates or grows fragments for an inode data pointer.
- `ufs_add_fragments()`, `ufs_alloc_fragments()`, and `ufs_alloccg_block()` implement allocation strategies.
- `ufs_bitmap_search()` scans cylinder-group free bitmaps using fragment pattern tables.
- `ufs_clusteracct()` updates 4.4BSD cluster summaries.
- `struct ufs_cg_private_info`, `struct ufs_cylinder_group`, and `struct ufs_sb_private_info` hold allocation bitmap and summary state.

## Control Flow
Freeing validates fragment/block alignment, locks `s_lock`, loads the target cylinder group, validates magic, flips free bits, updates fragment/block summary counters, marks buffers dirty, optionally syncs, and marks the superblock dirty.

Allocation starts in `ufs_new_fragments()`, which checks existing inode pointers, root-reserved space, preferred goal/cylinder group, and whether this is a new allocation, in-place fragment growth, or allocation-and-copy relocation. It updates inode block counts with overflow checks, writes the new pointer under `meta_lock`, clears newly allocated blocks, and frees old fragments when data moves.

`ufs_alloc_fragments()` searches preferred, quadratic-rehashed, then linear cylinder groups. It allocates full blocks directly or splits a larger free fragment run. `ufs_bitmap_search()` uses precomputed fragment tables to find suitable bit patterns near a goal.

## Dependencies
This file depends on cylinder-group caching from `cylinder.c`, UFS endian helpers, bitmap utilities from UFS headers/util code, Linux capabilities for reserved blocks, buffer-head I/O, inode block accounting, and the inode `meta_lock`.

## Integration Points
`inode.c` calls `ufs_new_fragments()` during `get_block` allocation and `ufs_free_blocks()`/`ufs_free_fragments()` during truncation and eviction. Cylinder cache state loaded by `ufs_load_cylinder()` is updated here. Superblock summary state is kept consistent for `statfs` and future allocation decisions.

## Risks
Fragment accounting is intricate: bitmap bits, `cg_frsum`, `cs_nffree`, `cs_nbfree`, cluster summaries, inode `i_blocks`, and superblock summaries must all stay consistent. Relocation rewrites page-cache buffer block numbers and can expose stale aliases if not cleaned. Allocation under root-reserved blocks depends on `CAP_SYS_RESOURCE`. Incorrect fragment table matching can allocate corrupt ranges.

## Test/Build Signals
Tests should create and grow files across fragment boundaries, extend short tails, force relocation when adjacent fragments are unavailable, free partial and full blocks, exercise synchronous mounts, fill filesystems past root-reserved space, and validate `fsck`/statfs summaries. Build signals include buffer-head, bitmap, capability, and UFS debug macro compilation.

