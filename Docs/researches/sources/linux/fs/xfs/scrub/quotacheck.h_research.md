# Research: sources/linux/fs/xfs/scrub/quotacheck.h

## Purpose
This header defines the shared state and record formats for live quotacheck scrub and repair.

## Important APIs/Data Structures
`struct xqcheck_dquot` stores recomputed block, inode, and realtime block counts plus state flags. Flags identify written, compared, and repaired records. `struct xqcheck` carries scrub context, per-type sparse counter arrays, a mutex, an inode scan, quota transaction hook state, and a hash table of shadow dquot transaction accounting. `xqcheck_counters_for` returns the counter array for a quota type.

## Control Flow
The only inline control flow maps `XFS_DQTYPE_USER`, `GROUP`, and `PROJ` to the corresponding array and asserts for invalid input. The rest is driven by `quotacheck.c` and `quotacheck_repair.c`.

## Dependencies
The header depends on `xfarray`, `xchk_iscan`, `xfs_dqtrx_hook`, `rhashtable`, and XFS quota type definitions.

## Integration Points
The structures are stored in `sc->buf` by `quotacheck.c` and reused by `quotacheck_repair.c` so scrub observations can be committed to dquots without recomputing.

## Risks
Callers must honor the flags so that compare and repair second passes can find observations not covered by normal dquot iteration. Invalid quota type input returns `NULL` after an assertion.

## Test/Build Signals
Compile coverage comes from live quotacheck scrub and repair. Runtime validation appears in callers through sparse-array updates and CHKD flag handling.
