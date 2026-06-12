# Research: sources/linux/fs/xfs/scrub/dqiterate.c

## Purpose
`dqiterate.c` implements an iterator over quota records that merges on-disk quota file mappings with incore dquot cache contents. It supports scrub/repair code that must visit all known dquots, including incore dquots whose backing quota file mapping may need recreation.

## Important APIs/Data Structures
- `xchk_dqiter_init()` initializes `struct xchk_dqiter` with scrub context, quota type, quota inode, invalid cached bmap, and starting id.
- `xchk_dquot_iter()` returns one referenced `struct xfs_dquot` per call, or zero at end.
- `xchk_dquot_iter_revalidate_bmap()` refreshes the cached quota file mapping if the quota inode fork sequence changed or no longer covers the cursor id.
- `xchk_dquot_iter_advance_bmap()` advances over sparse quota file holes to the next real on-disk mapping.
- `xchk_dquot_iter_advance_incore()` finds the next incore dquot id from the quota radix tree.

## Control Flow
The iterator starts from `cursor->id`. It locks the quota inode data map, validates the cached mapping, and if the current mapping is not real, advances to the next allocated quota file range. If that jump skips ids, it also queries the incore dquot tree for the next cached dquot. It chooses the lower of on-disk and incore ids, obtains the dquot via `xfs_qm_dqget`, advances the cursor past that id, and returns 1.

## Dependencies
This file depends on quota infrastructure (`xfs_qm`, quota inodes, dquot radix trees), bmap reads, inode data-map locks, scrub context, quota scrub declarations, and tracepoints. It assumes quota geometry such as `qi_dqperchunk`.

## Integration Points
Quota scrub and repair code can use this iterator to avoid separate scans of disk and incore state. The incore path is important for repairs that removed or need to reallocate quota file mappings but still have live dquots.

## Risks
The cached bmap is only valid while the quota fork sequence matches; missing revalidation would skip records or read stale holes. The iterator must not be called while holding quota file ILOCK, because it takes data-map locks internally. Sparse mappings and `XFS_DQ_ID_MAX` boundary handling must avoid wraparound.

## Test/Build Signals
Build requires quota support. Runtime tests should cover dense quota files, sparse holes, incore-only dquots, quota fork changes during iteration, max-id termination, corrupt bmap results, and dquot acquisition errors. Tracepoints for revalidate, bmap advance, incore advance, and returned id provide progress signals.
