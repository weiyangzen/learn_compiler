# Research: sources/linux/fs/xfs/xfs_quotaops.c

## Purpose
`xfs_quotaops.c` connects XFS quota manager operations to the VFS `quotactl_ops` interface. It translates generic quota types, flags, state structures, and limit blocks into XFS-specific quota manager calls.

## Important APIs/Data Structures
- `xfs_qm_fill_state` fills one `qc_type_state` with the quota inode number, file size/extent counts, and default grace periods.
- `xfs_fs_get_quota_state` reports accounting/enforcement status and in-core dquot count for all quota classes.
- `xfs_quota_type` maps VFS `USRQUOTA`, `GRPQUOTA`, and project quota identifiers to `XFS_DQTYPE_*`.
- `xfs_fs_set_info`, `xfs_fs_get_dqblk`, `xfs_fs_get_nextdqblk`, and `xfs_fs_set_dqblk` translate VFS quota control structures to `xfs_qm_scall_*` calls.
- `xfs_quota_flags` maps generic `FS_QUOTA_*` bits to XFS superblock/mount quota flags.
- `xfs_quotactl_operations` is the exported VFS operations table.

## Control Flow
Generic quota control calls enter through `xfs_quotactl_operations`. Each operation validates read-only and quota-enabled state as needed, translates generic type/flag values, and calls the lower-level quota syscall helper. State queries load quota inodes and return metadata; enable/disable toggles enforcement via `xfs_qm_scall_quotaon/off`; `rm_xquota` truncates quota files only when quotas are fully off.

## Dependencies
This file depends on VFS quota structures (`qc_state`, `qc_info`, `qc_dqblk`, `kqid`, `quotactl_ops`) and XFS mount, inode, icache, transaction, and quota manager helpers. It uses `init_user_ns` and `current_user_ns` for id conversions.

## Integration Points
The VFS uses `xfs_quotactl_operations` for quota user APIs. The file delegates actual state changes to `xfs_qm_syscalls.c` and quota inode loading to `xfs_qm.c`. It also reports quota inode metadata maintained by quota mount/initialization code.

## Risks
Flag translation must remain aligned with both VFS and XFS flag definitions. `xfs_quota_type` treats any non-user/non-group type as project quota, so callers must validate types before reaching this helper. `rm_xquota` refuses to run while quotas are on; tests should ensure this guard prevents truncating live quota accounting files.

## Test/Build Signals
Signals include successful compilation of the `quotactl_ops` table, quota state reporting through generic quotactl tools, enabling/disabling enforcement, setting grace timers, walking next dquot ids, and rejection of invalid flags or read-only operations.
