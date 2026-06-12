# Research: sources/linux/fs/xfs/xfs_quota.h

## Purpose
`xfs_quota.h` is the broader kernel-facing XFS quota header. It exposes quota predicates, transaction quota accounting structures, quota reservation APIs, inode dquot attachment APIs, and stubs that compile quota calls away when `CONFIG_XFS_QUOTA` is disabled.

## Important APIs/Data Structures
- `XFS_NOT_DQATTACHED` checks whether an inode is missing any required user/group/project dquot attachment.
- `XFS_QM_NEED_QUOTACHECK` detects enabled quota accounting without the corresponding checked flag in the superblock.
- `xfs_quota_chkd_flag` maps an XFS quota type to its checked bit.
- `struct xfs_dqtrx` tracks block, realtime block, delayed allocation, and inode quota reservations/deltas for one dquot within a transaction.
- `enum xfs_apply_dqtrx_type` and `struct xfs_apply_dqtrx_params` describe hook events for committing or unreserving transaction quota deltas.
- Public APIs include transaction reservation/application (`xfs_trans_reserve_quota_*`, `xfs_trans_apply_dquot_deltas`, `xfs_trans_unreserve_and_mod_dquots`), inode operations (`xfs_qm_vop_*`, `xfs_qm_dqattach*`), mount lifecycle, statvfs quota filtering, and block reservation helpers.

## Control Flow
Quota-enabled builds route transaction and inode operations into real quota code. Quota-disabled builds use inline functions/macros that return success, clear output dquot pointers, or do nothing. Most higher-level XFS code can call quota functions unconditionally and rely on this header to select real accounting or no-op behavior at compile time.

## Dependencies
The header depends on `xfs_quota_defs.h` and external XFS types such as `xfs_trans`, `xfs_inode`, `xfs_mount`, `xfs_dquot`, and `xfs_quotainfo`. Live quota hooks are conditional on `CONFIG_XFS_LIVE_HOOKS`.

## Integration Points
Transaction code uses `struct xfs_dqtrx` and the `xfs_trans_*quota*` APIs to reserve and apply quota deltas. Inode create, chown, rename, reflink, realtime allocation, and block mapping paths use the attachment and reservation helpers. VFS statfs can call `xfs_qm_statvfs` to present project-quota-limited filesystem statistics.

## Risks
The macros deliberately tolerate some unlocked checks, so callers must understand the documented race assumptions. Stub behavior in non-quota builds can hide missing accounting in code review because calls still compile and return success. Reservation counters mix persistent usage and delayed allocation reservations, which makes field selection errors high impact.

## Test/Build Signals
Important build signals are successful compilation with both `CONFIG_XFS_QUOTA=y` and disabled configurations, plus `CONFIG_XFS_LIVE_HOOKS` combinations. Runtime signals include correct quota reservation failures (`-EDQUOT`), successful unreserve paths, correct statfs clipping for project quotas, and no regressions in create/chown/remap paths.
