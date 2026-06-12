# Research: sources/linux/fs/xfs/libxfs/xfs_ag_resv.c

## Purpose
`xfs_ag_resv.c` implements per-allocation-group block reservations for metadata structures that can need space in a nearly full AG. It protects refcount, finobt, and rmapbt growth from ENOSPC by hiding reserved capacity from normal allocation accounting while tracking how much reservation remains in each `xfs_perag`.

## Important APIs/data structures
- `xfs_ag_resv_critical` reports whether a metadata or rmapbt reservation is dangerously low.
- `xfs_ag_resv_needed` returns the amount of reserved-but-unavailable space that an allocation must preserve.
- `xfs_ag_resv_init` computes metadata and rmapbt reservation requirements and initializes perag reservation counters.
- `xfs_ag_resv_free` releases both reservation pools at unmount or before geometry changes.
- `xfs_ag_resv_alloc_extent` and `xfs_ag_resv_free_extent` adjust reservation counters and transaction superblock deltas during allocation/free.
- The implementation operates on `pag->pag_meta_resv` and `pag->pag_rmapbt_resv` from `struct xfs_perag`.

## Control flow
Initialization calculates metadata reservation needs from refcountbt and finobt, tries to reserve them, and falls back to refcount-only metadata reservation if finobt reservation cannot be satisfied. It then calculates rmapbt needs and reserves those separately. Successful reservations decrement filesystem free-block accounting through `xfs_dec_fdblocks` and, for AG 0, reduce `m_ag_max_usable` so maximum per-AG allocations respect the reserved size.

Allocation from a reservation first consumes `ar_reserved`. Metadata allocations update reserved fdblocks for the reserved portion and normal fdblocks for any unreserved overrun. Rmapbt reservations are different because rmapbt blocks live in free space, so their reservation accounting avoids the same on-disk superblock updates. Freeing reverses the process by replenishing a reservation up to `ar_asked` before returning excess blocks to normal fdblocks.

## Dependencies
This file depends on reservation calculators from refcountbt, finobt, and rmapbt code, allocation AGF initialization, transaction superblock accounting, errortag failure injection, traces, and perag state from `xfs_ag.h`. It also uses mount fields such as `m_ag_max_usable`, `m_agbtree_maxlevels`, and `m_finobt_nores`.

## Integration points
The allocator calls `xfs_ag_resv_needed` when deciding whether an AG has enough usable space and calls allocation/free extent hooks to update accounting. Grow/shrink code frees and reinitializes reservations around AG geometry changes. Geometry reporting subtracts reservation needs from visible free blocks. Refcount, finobt, and rmapbt growth safety depends on these reservations staying consistent with actual btree usage.

## Risks
The accounting is subtle because metadata and rmapbt reservations hide different amounts of space and update fdblocks differently. A missed reserve/free hook can overstate free space, causing ENOSPC in metadata btree splits or corrupt superblock counters. The fallback path for finobt reservation preserves older behavior but leaves a reduced safety margin. Critical-low thresholds are heuristic and include failure-injection behavior.

## Test/build signals
Relevant tests include mount-time reservation initialization, reflink/refcount-heavy workloads in full AGs, rmapbt growth under fragmentation, finobt fallback on low space, grow/shrink reservation reinit, and errortag-driven failure paths. Build coverage should include configurations with and without reflink/rmapbt/finobt features because reservation ask/used calculations vary with those on-disk features.
