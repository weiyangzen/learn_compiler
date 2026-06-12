# Research: sources/linux/fs/xfs/libxfs/xfs_ialloc_btree.c

## Purpose

`xfs_ialloc_btree.c` implements the generic btree operations for XFS inode allocation btrees: the inobt, which tracks all inode chunks, and the finobt, which tracks inode chunks with free inodes. It provides cursor creation, block allocation/free callbacks, root updates, record/key conversion, verification, staged btree commit, record capacity math, sparse allocation mask conversion, reserve accounting, and cursor cache lifecycle.

## Important APIs/Data Structures

- `xfs_inobt_ops` and `xfs_finobt_ops` are the btree operation tables for inode and free-inode btrees. They set names, record/key/pointer sizes, sick masks, cursor duplication, root updates, block alloc/free, record initialization, comparisons, verifiers, and ordering checks.
- Buffer ops: `xfs_inobt_buf_ops` and `xfs_finobt_buf_ops` define magic numbers and read/write/structure verification.
- Cursor APIs: `xfs_inobt_init_cursor` and `xfs_finobt_init_cursor` allocate btree cursors, hold the perag group, attach the AGI buffer, and initialize current tree height from `agi_level` or `agi_free_level`.
- Root/block-count APIs: `xfs_inobt_set_root`, `xfs_finobt_set_root`, `xfs_inobt_mod_blockcount`, and `xfs_inobt_commit_staged_btree` update AGI roots, levels, and optional block counters.
- Allocation/free callbacks allocate btree blocks near a start pointer and free blocks later with `XFS_RMAP_OINFO_INOBT`; finobt can use the metadata reservation unless `m_finobt_nores` is set.
- Sizing helpers: `xfs_inobt_maxrecs`, `xfs_iallocbt_maxlevels_ondisk`, `xfs_finobt_calc_reserves`, and `xfs_iallocbt_calc_size`.
- Sparse helpers: `xfs_inobt_irec_to_allocmask` expands a 16-bit holemask to a 64-bit physical inode allocation mask; debug builds can validate `ir_count` with `xfs_inobt_rec_check_count`.

## Control Flow

Generic btree code calls this file through `xfs_btree_ops`. On insert/split, allocation callbacks obtain one AG block, update AGI block counters if enabled, and return a short-form pointer. On merge/delete, free callbacks decrement counters and queue the btree block for deferred freeing. Root changes update the appropriate AGI root and level fields and log them. Read/write verifiers check magic, optional CRC v5 headers, levels, and max records before allowing metadata access. Cursor constructors attach perag group lifetime to the cursor and read current levels from the AGI.

## Dependencies

The file depends on generic XFS btree infrastructure, btree staging, inode geometry, AGI logging from `xfs_ialloc.c`, free-space allocation/free helpers, rmap owner info, health masks, transaction and buffer APIs, and perag/group helpers. It uses on-disk format definitions from `xfs_format.h` and address macros from the XFS mount geometry.

## Integration Points

- `xfs_ialloc.c` uses these cursors and ops for all inobt/finobt lookup, insert, update, delete, and counting operations.
- AGI fields defined in `xfs_format.h` are updated here for btree root, level, and block counters.
- Online repair can build staged inobt/finobt trees and commit roots through `xfs_inobt_commit_staged_btree`.
- Health reporting is integrated through `XFS_SICK_AG_INOBT` and `XFS_SICK_AG_FINOBT` in the btree ops.
- Per-AG reservation setup uses `xfs_finobt_calc_reserves` to estimate required and used finobt blocks.

## Risks

- The inobt and finobt share record formats but have different roots, health masks, reservation behavior, and lifecycle semantics; using the wrong ops table corrupts metadata.
- AGI block counters are optional behind the inobtcounts feature; updating them unconditionally would corrupt older formats, while skipping them on enabled filesystems breaks reserve accounting.
- Verifier max-level and max-record calculations are derived from inode geometry; bad geometry or stale setup can cause false verifier failures.
- Sparse holemask conversion must match `xfs_ialloc.c` semantics or sparse chunk freecount and deletion logic will diverge.
- Staged btree commit replaces roots and levels; callers must invalidate/free the old tree as the function comment requires.

## Test/Build Signals

- Build signals include generic btree API compatibility, cursor cache init/destroy, and `DEBUG`/`XFS_WARN` variants of record count checking.
- Runtime signals include btree verifier CRC/corruption errors, AGI root/level logging, inobt/finobt sickness, block count mismatches, and metadata reservation accounting failures.
- Tests should cover cursor allocation, btree split/merge, finobt reserve and no-reserve modes, staged repair commit, sparse record allocation mask conversion, and filesystems with and without inobtcounts.
