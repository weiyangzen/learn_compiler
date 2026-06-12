# Research: sources/linux/fs/xfs/libxfs/xfs_alloc.c

## Purpose
`xfs_alloc.c` is the core XFS free-space allocator and free path for data-device allocation groups. It maintains AG free-space btrees, the AG freelist, AGF verification and logging, busy extent avoidance, reservation-aware space checks, deferred frees, and public allocation modes for exact, near, this-AG, start-AG, and first-AG allocation.

## Important APIs/data structures
- Global state includes `xfs_extfree_item_cache` and `xfs_alloc_wq`.
- Geometry/accounting helpers include `xfs_agfl_size`, `xfs_refc_block`, `xfs_prealloc_blocks`, `xfs_alloc_set_aside`, `xfs_alloc_ag_max_usable`, `xfs_alloc_compute_maxlevels`, `xfs_alloc_longest_free_extent`, and `xfs_alloc_min_freelist`.
- Btree record helpers include `xfs_alloc_lookup_ge`, `xfs_alloc_lookup_le`, `xfs_alloc_get_rec`, `xfs_alloc_btrec_to_irec`, and `xfs_alloc_check_irec`.
- Public allocation/free APIs include `xfs_alloc_fix_freelist`, `xfs_alloc_vextent_this_ag`, `xfs_alloc_vextent_start_ag`, `xfs_alloc_vextent_first_ag`, `xfs_alloc_vextent_exact_bno`, `xfs_alloc_vextent_near_bno`, `xfs_free_extent`, `__xfs_free_extent`, `xfs_free_ag_extent`, and `xfs_free_extent_later`.
- AGF/AGFL APIs include `xfs_read_agf`, `xfs_alloc_read_agf`, `xfs_alloc_read_agfl`, `xfs_alloc_get_freelist`, `xfs_alloc_put_freelist`, `xfs_alloc_log_agf`, `xfs_validate_ag_length`, and buffer ops for AGF/AGFL.
- Query helpers include `xfs_alloc_query_range`, `xfs_alloc_query_all`, `xfs_alloc_has_records`, and `xfs_agfl_walk`.

## Control flow
Allocation starts with argument normalization in `xfs_alloc_vextent_check_args`, prepares an AG with `xfs_alloc_vextent_prepare_ag`, and ensures the AGFL has enough blocks through `xfs_alloc_fix_freelist`. Space availability subtracts AGFL minimums, per-AG reservations, minleft requirements, alignment slop, and transaction constraints before a real allocation is attempted.

Actual allocation uses either exact lookup in the by-block btree, best-fit by-size search, or a near-allocation search that walks bnobt and cntbt cursors together for locality. Candidate extents are trimmed around busy extents, aligned, length-adjusted for `prod/mod`, then removed from both free-space btrees by `xfs_alloc_fixup_trees`. Finish logic inserts reverse mappings when needed, updates AGF/perag counters, consumes reservations, sets `fsbno`, and updates statistics.

Freeing first fixes the freelist, validates the AG-relative extent against the locked AGF, optionally removes rmap records, merges with left/right free neighbors in the bnobt, updates the cntbt, fixes `agf_longest`, increments free counters, replenishes reservations, and inserts a busy extent. Deferred free helpers create sorted extent-free intent items for transaction completion or autoreap rollback.

## Dependencies
The file depends on XFS btree, allocation btree, rmap, extent-busy, transaction, buffer, log, health, errortag, trace, perag, reservation, and extfree-intent subsystems. It uses AGF/AGFL on-disk structures, endian helpers, checksumming/verifier APIs, and transaction superblock accounting.

## Integration points
Block mapping, inode allocation, metadata btree code, grow/shrink, repair, scrub, and transaction intent recovery all rely on this allocator. `xfs_alloc_btree.c` calls freelist get/put for btree block splits and joins. `xfs_ag_resv.c` hooks into allocation/free accounting. VFS-level file operations indirectly reach this code through XFS block mapping and delayed allocation conversion.

## Risks
This file is corruption-sensitive. Dual btree updates must keep bnobt and cntbt logically identical, `agf_longest` must stay synchronized with cntbt, and AGF/perag counters must match after every allocation, free, AGFL move, and transaction roll. Busy extent flushing can return retry/deadlock signals; ignoring them can reuse recently freed blocks unsafely. AGFL reset intentionally leaks blocks to keep the filesystem online, so repair must recover them later. Lock ordering around `t_highest_agno` prevents AGF deadlocks across repeated allocations in one transaction.

## Test/build signals
Testing should cover exact, near, best-fit, start-AG wrap, first-AG non-wrap, small AGFL allocation, busy extent trim/flush, rmap update/no-update, reservation-backed allocation, deferred free, autoreap cancel/commit, AGFL corruption reset, AGF verifier failures, and query helpers. Build coverage should include debug, rmapbt, reflink, finobt, online repair, and no-crc/v4 compatibility where enabled.
