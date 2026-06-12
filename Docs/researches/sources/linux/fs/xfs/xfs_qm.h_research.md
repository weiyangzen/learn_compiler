# Research: sources/linux/fs/xfs/xfs_qm.h

## Purpose
`xfs_qm.h` is the internal quota manager header for XFS. It defines the mount-scoped quota manager state, default quota limit storage, dquot transaction accounting containers, and the quota manager entry points used by quota syscalls, mount/unmount, inode operations, and transaction code.

## Important APIs/Data Structures
- `struct xfs_quotainfo` holds per-filesystem quota state: radix trees for user/group/project dquots, quota inode pointers, the quota metadata directory inode, dquot LRU and shrinker state, quota-off serialization, dquot chunk sizing, default limits, expiration bounds, and live quota update hooks.
- `struct xfs_quota_limits` and `struct xfs_def_quota` represent default hard/soft limits and grace-period values for block, inode, and realtime block resources.
- `xfs_dquot_tree`, `xfs_quota_inode`, and `xfs_get_defquota` select the correct quota tree, quota inode, or default limit set for a `xfs_dqtype_t`.
- `struct xfs_dquot_acct` stores per-transaction quota deltas, grouped by user/group/project quota type and limited by `XFS_QM_TRANS_MAXDQS`.
- Exported quota manager APIs include mount lifecycle (`xfs_qm_mount_quotas`, `xfs_qm_unmount`, `xfs_qm_destroy_quotainfo`), syscall helpers (`xfs_qm_scall_*`), inode attachment helpers (`xfs_qm_dqattach*`, `xfs_qm_vop_*`), and quota transaction logging (`xfs_trans_mod_dquot`, `xfs_trans_dqjoin`, `xfs_trans_log_dquot`).

## Control Flow
This header does not implement full control flow, but it defines the routing used by the implementation. Callers identify a quota type, inline selectors choose the correct tree/inode/default record, and the implementation in `xfs_qm.c` and syscall wrappers use those selectors to attach, allocate, scan, purge, or update dquots. Transaction paths use `struct xfs_dquot_acct` to collect deltas until commit applies them.

## Dependencies
The header depends on `xfs_dquot_item.h` and `xfs_dquot.h` for dquot item/logging definitions. It also uses kernel radix trees, mutexes, list LRU, shrinkers, hooks, and XFS core types from headers included by its consumers.

## Integration Points
`xfs_qm.c` supplies quota manager lifecycle and inode helper implementations. `xfs_qm_syscalls.c` implements the `xfs_qm_scall_*` APIs. `xfs_quotaops.c` exposes them through VFS `quotactl_ops`. `xfs_quota.h` exposes selected quota functions to the broader filesystem, including no-op stubs when quota support is disabled.

## Risks
The inline type selectors assert on invalid quota types but still return `NULL`; misuse outside asserted builds could cause null dereferences. `xfs_quotainfo` owns many lifetimes at once: quota inode references, dquot radix-tree membership, LRU membership, shrinker registration, and live repair hooks. Consumers must pair initialization and teardown carefully.

## Test/Build Signals
Build coverage depends on `CONFIG_XFS_QUOTA` consumers compiling against this header. Runtime signals include successful quota mount, quotacheck, quotactl operations, dquot reclaim, and live hook users. The header itself is sensitive to struct layout and exported prototypes matching the implementation files.
