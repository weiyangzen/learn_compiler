# Research: sources/linux/fs/xfs/libxfs/xfs_ag.c

## Purpose
`xfs_ag.c` manages XFS allocation-group lifecycle and geometry. It initializes and frees in-core `xfs_perag` structures, reads AG headers to rebuild in-core filesystem counters, prepares headers for newly grown AGs, shrinks or extends the final AG, computes growfs deltas, and reports AG geometry.

## Important APIs/data structures
- `xfs_initialize_perag`, `xfs_free_perag_range`, `xfs_initialize_perag_data`, and `xfs_update_last_ag_size` manage `struct xfs_perag` population and summary counters.
- `xfs_ag_block_count` and `xfs_agino_range` derive per-AG block and inode-number ranges.
- `struct aghdr_init_data` carries AG header initialization state, including AG number, size, delayed-write buffer list, free-space accounting, and btree ops.
- `xfs_ag_init_headers` initializes SB, AGF, AGFL, AGI, bnobt/cntbt roots, inode btrees, rmapbt, and refcountbt roots for a new AG.
- `xfs_ag_shrink_space`, `xfs_growfs_compute_deltas`, `xfs_ag_extend_space`, and `xfs_ag_get_geometry` implement grow/shrink and reporting operations.

## Control flow
Mount-time data initialization loops over AGs, reads AGF and AGI buffers, accumulates free blocks, freelist blocks, btree blocks, inode counts, and free inode counts, validates the totals against the superblock, then updates in-core counters. Per-AG allocation computes static geometry and inserts each `xfs_perag` into the generic group infrastructure.

For growfs, `xfs_ag_init_headers` walks a local table of header/root block descriptors, fills uncached buffers through small initializer functions, and queues them for delayed write. For shrink, `xfs_ag_shrink_space` locks AGI/AGF, checks the last AG invariants, disables reservations, allocates the range being removed exactly from free space, adjusts AGI/AGF lengths, reinitializes reservations, and updates in-core geometry. Extension performs the inverse: lengthen AGI/AGF, remove nonexistent rmaps for the new range, free the new extent, and refresh geometry.

## Dependencies
This file depends on allocation, inode allocation, rmap, refcount, btree, buffer, transaction, health, error, mount, and group infrastructure. It relies on `xfs_alloc_read_agf`, `xfs_ialloc_read_agi`, `xfs_alloc_vextent_exact_bno`, `xfs_free_extent`, `xfs_rmap_free`, `xfs_ag_resv_init`, and btree buffer ops from allocation and inode btree modules.

## Integration points
Mount and recovery call the perag and counter initialization helpers. Growfs and shrink paths call the header initialization, delta computation, extend, and shrink functions. Scrub/ioctl geometry reporting uses `xfs_ag_get_geometry`. The functions update `xfs_perag` fields consumed by allocation, inode allocation, health reporting, and btree verifiers.

## Risks
The highest-risk areas are geometry mismatches between AGF and AGI, stale per-AG block counts after grow/shrink, reservation reinitialization failures during shrink, and incorrect initial free-space/rmap records when an internal log or optional btrees are present. The shrink path holds AGF/AGI across transaction rolls to avoid allocation races and lock-order inversions; changing that ordering can create deadlocks or corruption.

## Test/build signals
Build signals include successful compilation with rmapbt, reflink, finobt, and realtime-related configurations. Runtime tests should cover mount counter rebuild, growfs adding full and short AGs, shrink of the final AG, failure injection around reservation reinit, internal-log AG initialization, and geometry ioctl output. xfstests growfs/shrink and repair/scrub suites are the most relevant validation sources.
