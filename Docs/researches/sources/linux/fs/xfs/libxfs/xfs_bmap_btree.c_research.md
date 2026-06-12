# Research: sources/linux/fs/xfs/libxfs/xfs_bmap_btree.c

## Purpose

`xfs_bmap_btree.c` implements the block-mapping btree, known as the bmbt, for XFS inode forks. It provides record packing/unpacking, root conversion between ondisk dinode-root and incore btree-block layouts, btree cursor operations, btree block allocation/freeing, buffer verification, root resizing, staged-tree commit, owner change, sizing helpers, and cursor cache lifecycle.

This file supplies the btree mechanics used by `xfs_bmap.c` when an inode fork has too many extents for extent-list format.

## Important APIs and Data Structures

- `xfs_bmbt_init_block`: initialize a bmbt block in a buffer or in memory with the inode number as owner.
- `xfs_bmdr_to_bmbt` / `xfs_bmbt_to_bmdr`: convert inode-root btree representation between disk root (`xfs_bmdr_block`) and incore long-format btree block.
- `xfs_bmbt_disk_get_all`, `xfs_bmbt_disk_get_blockcount`, `xfs_bmbt_disk_get_startoff`, `xfs_bmbt_disk_set_all`: encode/decode compact bmbt records into `struct xfs_bmbt_irec`.
- `xfs_bmbt_init_cursor`: allocate and initialize a btree cursor for a data, attr, or staging fork.
- `xfs_bmbt_ops`: `struct xfs_btree_ops` table wiring the bmbt into generic XFS btree code.
- `xfs_bmbt_buf_ops`: verifier operations for bmbt blocks.
- `xfs_bmap_broot_realloc`: resize the incore inode-root btree buffer and move pointer arrays into the correct layout.
- `xfs_bmbt_commit_staged_btree`: replace a real inode fork with a staged fake-root fork after btree rebuilding.
- `xfs_bmbt_change_owner`: update btree block owners during fork ownership transfers or recovery.
- `xfs_bmbt_calc_size`, `xfs_bmbt_maxrecs`, `xfs_bmdr_maxrecs`, `xfs_bmbt_maxlevels_ondisk`: capacity and sizing helpers.
- `xfs_bmbt_init_cur_cache` / `xfs_bmbt_destroy_cur_cache`: cursor slab cache lifecycle.

## Control Flow

Record conversion is bitfield-based. `xfs_bmbt_disk_get_all` decodes `l0/l1` into start offset, start block, block count, and written/unwritten state. `xfs_bmbt_disk_set_all` performs the inverse after asserting that fields fit their configured bit widths and that state is valid.

Root conversion handles the special inode-root layout. `xfs_bmdr_to_bmbt` initializes an incore btree block, copies level and record count, then copies keys and pointers from the compact dinode layout to the incore root positions. `xfs_bmbt_to_bmdr` validates the incore root header, including CRC-era fields when present, and copies keys/pointers back to the dinode-root layout.

Generic btree integration flows through `xfs_bmbt_ops`. Cursor duplication and cursor update preserve bmbt-specific state such as `XFS_BTREE_BMBT_WASDEL` and accumulated allocated btree blocks. `xfs_bmbt_alloc_block` allocates one filesystem block for a btree split, handles low-space fallback, charges inode blocks and quota, and returns a long pointer. `xfs_bmbt_free_block` schedules the btree block for freeing and reverses inode/quota accounting.

Search ordering is keyed by file offset. Key initialization uses the record start offset; high-key initialization uses the last covered file offset. `keys_inorder`, `recs_inorder`, and `keys_contiguous` enforce sorted, non-overlapping file ranges for btree validation and bulk operations.

Verifier control flow is in `xfs_bmbt_read_verify` and `xfs_bmbt_write_verify`. Read verification checks CRC first, then structural validity. Write verification checks structure and recalculates CRC. `xfs_bmbt_verify` validates magic, v5 headers when CRCs are enabled, btree level bounds against computed mount maximums, and record capacity for the block level.

Root resizing uses `xfs_bmap_broot_realloc`. Growing allocates or reallocates the root buffer, then moves pointer entries because records are adjacent to the header but pointers live after the key array. Shrinking moves pointers first, then reallocates. Zero records free the root because bmbt roots do not represent an empty btree; the fork should switch to extent format.

Staged-tree commit destroys the old real fork, shallow-copies the staging fork, selects extent or btree inode log flags, logs the inode, and commits the fake-root btree through generic staging helpers.

## Dependencies

This file includes platform, filesystem format, mount, inode, transaction, allocation, generic btree, btree staging, bmap btree, bmap, error, quota, trace, rmap, and allocation-group headers. Important external services are:

- generic XFS btree framework for cursor allocation, lookup/update/insert/delete, block verification, owner changes, staging roots, and size calculations;
- XFS allocation for btree block allocation and deferred freeing;
- rmap owner helpers for bmbt blocks;
- transaction and quota accounting for inode block count changes;
- buffer verifiers and CRC helpers for on-disk btree block I/O;
- inode fork sizing and root reallocation helpers;
- mount feature checks such as CRC support and bmbt max-level arrays computed by bmap code.

## Integration Points

`xfs_bmap.c` uses this file whenever an inode fork is in btree format or needs to convert to/from btree format. The cursor returned by `xfs_bmbt_init_cursor` is passed to generic btree functions and to bmap extent-update helpers. The record encoding helpers are used by both btree code and bmap code to translate between generic btree records and XFS extent records.

`xfs_bmbt_buf_ops` is used by bmap reads of btree blocks and by transaction buffer I/O. `xfs_bmap_broot_realloc` is called by format conversion and generic btree root-split/root-shrink paths through the ops table. Staged btree commit integrates with rebuild/repair-style flows that construct a fake fork and then atomically install it.

## Risks

- Bmbt record packing is highly constrained by fixed bit widths; an out-of-range field would corrupt record decoding.
- Inode-root layout differs from regular btree blocks. Incorrect key/pointer address calculations or pointer moves during resize can silently corrupt the root.
- Btree block allocation updates inode block counts, quota, transaction low-space state, and reverse-map owner information; missing any of these breaks accounting or recovery.
- The verifier cannot know the exact fork for a block, so level checking is conservative. Later cursor/path checks must catch fork-specific corruption.
- `xfs_bmbt_change_owner` intentionally permits invalid-owner cursor mode; misuse could bypass owner validation beyond the intended transfer/recovery window.
- Staged commit shallow-copies fork contents after destroying the old fork, so ownership of allocated fork memory must be clear before commit.

## Test and Build Signals

- Build signals include successful construction of the `xfs_bmbt_ops` and `xfs_bmbt_buf_ops` tables and exported helper prototypes matching `xfs_bmap_btree.h`.
- Runtime verifier failures surface as `-EFSBADCRC` or `-EFSCORRUPTED` through `xfs_verifier_error` and `trace_xfs_btree_corrupt`.
- Allocation failure paths return `-ENOSPC` when unreserved btree splits cannot allocate, or set `stat = 0` when allocation cannot find space.
- Cursor cache initialization failure returns `-ENOMEM`.
- Debug assertions check root format, record field widths, nonzero btree root level, sibling sentinels, and cursor/fork restrictions such as no CoW fork bmbt cursor.
