# Research: sources/linux/fs/xfs/xfs_qm_syscalls.c

## Purpose
`xfs_qm_syscalls.c` implements XFS-specific quota control actions behind the VFS quota operations: enabling/disabling enforcement, truncating quota files, setting limits/defaults, and reading quota records.

## Important APIs/Data Structures
- `xfs_qm_scall_quotaoff` disables enforcement bits in-core and in the superblock; quota accounting itself is no longer turned off.
- `xfs_qm_scall_quotaon` enables enforcement bits after verifying accounting is enabled in the superblock.
- `xfs_qm_scall_trunc_qfile` and `xfs_qm_scall_trunc_qfiles` load quota inodes and truncate selected quota files when quota accounting is off.
- `xfs_setqlim_limits` validates and applies soft/hard limit pairs; `xfs_setqlim_timer` applies either default grace periods or per-dquot expiration times.
- `xfs_qm_scall_setqlim` updates one dquot or id-zero defaults for block, realtime block, and inode limits/timers.
- `xfs_qm_scall_getquota` and `xfs_qm_scall_getquota_next` fill `qc_dqblk` records from existing dquots, with default-limit fallback for missing nonzero ids.

## Control Flow
Quota-off rejects flags that are already off, warns if asked to disable accounting, clears only enforcement bits under `qi_quotaofflock`, updates `sb_qflags`, and syncs the superblock. Quota-on masks to enforcement bits, verifies accounting, updates the superblock first, syncs it, and then sets in-core enforcement if accounting is active in-core. Limit updates allocate/get the dquot, start a quota-limit transaction, join and lock the dquot, apply selected limit/timer fields, adjust timers for nonzero ids, mark/log the dquot, commit, and release. Quota reads get an existing dquot without allocation and return `-ENOENT` for uninitialized dquots unless defaults can be shown.

## Dependencies
This file depends on superblock synchronization, quota inode loading, transactions, dquot lookup/locking/logging, inode cache flushing, and VFS `qc_dqblk` field masks. It uses `xfs_qm.h` defaults and dquot state helpers from the quota subsystem.

## Integration Points
`xfs_quotaops.c` calls these functions from VFS quotactl handlers. `xfs_qm.c` provides quota inode loading and dquot cache functions. Superblock quota flags are shared with mount handling in `xfs_qm_bhv.c` and quota initialization in `xfs_qm_mount_quotas`.

## Risks
Accounting cannot be turned off, but callers may still pass accounting flags; the function warns and ignores them. Limit validation is per-resource; if a hard limit is below soft, the helper returns false but the caller continues with other resources, so partial field updates are possible. Root dquot id zero doubles as default quota storage, so timer and limit semantics differ for id zero versus normal ids. Superblock sync failures can leave in-core and on-disk enforcement state divergent.

## Test/Build Signals
Useful tests include quotaon/off enforcement toggles, invalid enforcement without accounting, truncating quota files only when quotas are off, setting id-zero defaults, soft/hard validation, timer visibility when enforcement is disabled, `getquota` default fallback for missing dquots, and `get_nextdqblk` id advancement.
