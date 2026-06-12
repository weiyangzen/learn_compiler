# Research: sources/linux/fs/xfs/scrub/quota.h

## Purpose
This header declares shared quota scrub helpers, especially quota type mapping and dquot iteration state.

## Important APIs/Data Structures
It declares `xchk_quota_to_dqtype`, `xchk_dqiter_init`, and `xchk_dquot_iter`. `struct xchk_dqiter` tracks scrub context, quota inode, cached bmap for a dquot, next id, quota type, and quota data fork sequence number.

## Control Flow
The header itself has no implementation flow. Callers initialize a cursor for a quota type and repeatedly call `xchk_dquot_iter` until it returns an end condition, dquot, or error.

## Dependencies
The structure depends on `struct xfs_scrub`, `struct xfs_inode`, `struct xfs_bmbt_irec`, and XFS dquot type/id typedefs.

## Integration Points
`quota.c`, `quota_repair.c`, `quotacheck.c`, and `quotacheck_repair.c` all use this iterator to traverse known dquots without duplicating quota-file mapping logic.

## Risks
Correctness depends on the iterator detecting stale cached mappings through `if_seq` and keeping its dquot id cursor monotonic. Callers must release returned dquots.

## Test/Build Signals
Build signals come from all quota scrub and repair files. Runtime signals are the iterator's return values and caller checks around released dquot references.
