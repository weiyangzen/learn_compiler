# Research: sources/linux/fs/xfs/libxfs/xfs_ialloc.c

## Purpose

`xfs_ialloc.c` implements XFS on-disk inode allocation and free logic. It manages inobt/finobt records, initializes inode clusters, allocates new inode chunks from free space, chooses allocation groups, maps inode numbers to buffers, verifies AGI buffers, maintains AGI and superblock counts, and provides helpers for scrub/grow/shrink validation.

## Important APIs/Data Structures

- Inobt record helpers: `xfs_inobt_lookup`, `xfs_inobt_get_rec`, `xfs_inobt_btrec_to_irec`, `xfs_inobt_check_irec`, `xfs_inobt_rec_freecount`, and `xfs_inobt_insert_rec`.
- Inode cluster initialization: `xfs_ialloc_inode_init` stamps new `struct xfs_dinode` records, logs inode-create intent for v3 inodes, calculates CRCs, and queues/logs inode buffers.
- Sparse chunk helpers: `xfs_align_sparse_ino`, `__xfs_inobt_can_merge`, `__xfs_inobt_rec_merge`, `xfs_inobt_insert_sprec`, and `xfs_finobt_insert_sprec`.
- Allocation path: `xfs_ialloc_ag_alloc`, `xfs_dialloc_good_ag`, `xfs_dialloc_try_ag`, `xfs_dialloc_pick_ag`, and exported `xfs_dialloc`.
- Free path: `xfs_difree_inode_chunk`, `xfs_difree_inobt`, `xfs_difree_finobt`, and exported `xfs_difree`.
- Mapping and AGI I/O: `xfs_imap_lookup`, exported `xfs_imap`, `xfs_ialloc_log_agi`, `xfs_read_agi`, and `xfs_ialloc_read_agi`.
- Verification and inspection: `xfs_agi_verify`, `xfs_agi_read_verify`, `xfs_agi_write_verify`, `xfs_ialloc_has_inodes_at_extent`, `xfs_ialloc_count_inodes`, `xfs_ialloc_setup_geometry`, `xfs_ialloc_calc_rootino`, and `xfs_ialloc_check_shrink`.

## Control Flow

Inode allocation starts in `xfs_dialloc`. It chooses a start AG from the parent inode, directory rotor, or metadata location, checks inode count ceilings and low-space behavior, then scans AGs with trylock first and blocking locks on retry. `xfs_dialloc_try_ag` reads and locks the AGI; if there are no free inodes and allocation is allowed, it calls `xfs_ialloc_ag_alloc` to allocate a new full or sparse inode chunk, initializes the inode buffers, inserts inobt and finobt records, updates AGI/perag/superblock counts, and rolls the transaction before allocating one inode.

Once an AG has free inodes, `xfs_dialloc_ag` uses finobt if available, otherwise the inobt-only search. The finobt path finds a chunk near the parent or at `agi_newino`, clears one free bit, updates or deletes the finobt record, mirrors the update into inobt, then decrements AGI/perag/superblock free counts. The inobt-only path searches near the parent within a bounded distance, then `agi_newino`, then the whole AG.

Freeing starts in `xfs_difree`, validates that the inode belongs to the supplied perag, reads the AGI, updates the inobt record, and then updates finobt if enabled. If freeing makes an entire chunk free and chunk deletion is allowed, it deletes the inobt record, frees the physical inode chunk extents later in the transaction, adjusts inode/free counts, and reports the cluster through `struct xfs_icluster`. Otherwise it only sets the free bit and increments free counts.

`xfs_imap` maps an inode to disk by validating inode decomposition, optionally looking up untrusted inode numbers in inobt, and either using direct cluster arithmetic or an inobt lookup for unaligned chunks.

## Dependencies

The file depends on XFS mount and inode geometry, generic btree operations, inode allocation btree cursors, free-space allocation, transaction/buffer logging, inode buffer verification, icreate log items, random generation numbers, rmap owner info, AG/perag helpers, error injection, and health marking. It relies heavily on the format definitions in `xfs_format.h`.

## Integration Points

- `xfs_ialloc_btree.c` supplies inobt/finobt cursor operations used throughout this file.
- `xfs_health.h` is used to mark AGI/inobt sickness after metadata read or allocation corruption failures.
- `xfs_group` references are held indirectly through perag btree cursors.
- Inode creation uses this file to reserve an on-disk inode before higher-level inode initialization.
- Scrub/repair and grow/shrink code use the exported record counting, extent packing, and shrink checks.

## Risks

- AGI count, perag count, and superblock count updates must stay synchronized across transaction rolls and error paths.
- Sparse inode chunks are easy to mishandle because physical allocation, free inode bits, holemask bits, and inobt/finobt lifecycle do not mean the same thing.
- The finobt is redundant metadata; allocation and free paths intentionally update it independently from inobt to detect divergence. Copying records blindly would hide corruption.
- `xfs_dialloc` can roll the transaction, so stale transaction pointers in callers are unsafe.
- Incorrect inode mapping can read or write the wrong inode buffer; untrusted inode numbers require btree validation.
- Chunk deletion is constrained by block size and sparse allocation; freeing the wrong extent range would corrupt non-inode metadata.

## Test/Build Signals

- Build signals touch inode creation, unlink/free, AGI verification, btree cursor APIs, transaction logging, and scrub helpers.
- Runtime signals include AGI verifier errors, `XFS_SICK_AG_AGI`, `XFS_SICK_AG_INOBT`, finobt/inobt mismatch corruption, allocation of known in-use inode alerts, and freecount debug assertions.
- Tests should cover inode allocation under low space, max inode count limits, sparse inode chunk merge/fill, finobt enabled/disabled, parent-near allocation, root inode allocation, full chunk deletion, untrusted `xfs_imap`, AG shrink checks, and log recovery of v3 inode initialization.
