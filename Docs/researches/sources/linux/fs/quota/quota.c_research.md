# Research: sources/linux/fs/quota/quota.c

## Purpose
`quota.c` is the quotactl syscall bridge. It validates user commands, checks permissions, resolves a target superblock or file descriptor, translates legacy and XFS-style userspace quota structures into generic VFS `qc_*` structures, and dispatches operations through `struct quotactl_ops`.

## Important APIs/data structures
Primary entry points are `SYSCALL_DEFINE4(quotactl)` and `SYSCALL_DEFINE4(quotactl_fd)`. Important helpers include `check_quotactl_permission`, `quota_quotaon`, `quota_quotaoff`, `quota_getquota`, `quota_setquota`, `quota_getxquota`, `quota_setxquota`, `quota_getxstate`, `quota_getxstatev`, and `do_quotactl`. Data structures include `if_dqblk`, `if_nextdqblk`, `if_dqinfo`, `fs_disk_quota`, `fs_quota_stat`, `fs_quota_statv`, `qc_dqblk`, `qc_info`, and `qc_state`.

## Control flow
`quotactl` decodes the command into command and quota type. A null device path is accepted only for global `Q_SYNC`. For `Q_QUOTAON`, the quota file path is resolved before grabbing the superblock to avoid mount-lock deadlocks. `quotactl_block` looks up the block-device superblock, optionally waits for thawed state, and takes `s_umount` shared or exclusive depending on the command. `do_quotactl` validates filesystem quota support, checks permissions through capability and LSM hooks, and dispatches the command. `quotactl_fd` performs the same dispatch on the mount from an open fd, using mount write protection for write commands.

## Dependencies
The file depends on VFS superblock lookup, block device lookup under `CONFIG_BLOCK`, LSM hooks, capability checks, user namespace id mapping, user-copy helpers, mount write accounting, nospec type masking, and filesystem-provided `s_qcop` methods.

## Integration points
The file is the user ABI entry to both generic VFS quotas and filesystem-specific quota implementations such as XFS-style quota control. It calls into `dquot_quotactl_sysfile_ops` or filesystem `quotactl_ops` through `sb->s_qcop`, and it uses `qtype_enforce_flag` shared with `dquot.c` enforcement toggles.

## Risks
ABI compatibility is the main risk: legacy quota structs, XFS-compatible structs, compat alignment fixups, bigtime timer fields, and project quota state must remain stable. Locking around frozen superblocks and quota on/off must avoid deadlocks. User namespace mapping failures must reject operations consistently. Some read-looking commands can allocate dquots, so `quotactl_cmd_write` intentionally treats them as write-blocking operations.

## Test/build signals
Build signals are syscall availability and references to `CONFIG_BLOCK` and compat helpers. Runtime tests should cover `quotactl` and `quotactl_fd`, all quota types, permission checks for own vs admin queries, quotaon/off under frozen filesystems, compat ABI paths, XFS-style state queries, `Q_GETNEXTQUOTA`, and global `Q_SYNC`.
