# Research: sources/linux/fs/xfs/xfs_qm_bhv.c

## Purpose
`xfs_qm_bhv.c` contains quota behavior glue for mount-time quota state handling and quota-aware `statvfs` reporting. It validates whether requested quota state transitions are allowed during mount and restores on-disk quota state for metadir filesystems.

## Important APIs/Data Structures
- `xfs_fill_statvfs_from_dquot` clamps `kstatfs` block and inode totals/free counts according to a project dquot's soft or hard limits.
- `xfs_qm_statvfs` fetches the project dquot for an inode project id and applies quota-limited statistics.
- `xfs_qm_validate_state_change` determines whether changing quota accounting/enforcement is prohibited because the device is read-only or mounted with norecovery.
- `xfs_qm_newmount` compares on-disk quota state and requested in-core quota flags, decides whether quota mount can proceed immediately, or defers until quotacheck.
- `xfs_qm_resume_quotaon` restores accounting/enforcement flags from the superblock for metadir filesystems when no quota mount options override them.

## Control Flow
At mount, `xfs_qm_newmount` reads superblock quota flags, validates state changes, and either invokes `xfs_qm_mount_quotas` immediately when quota accounting is already checked or clears `m_qflags` and reports that quotas must be mounted later. For `statvfs`, `xfs_qm_statvfs` looks up the project dquot, locks it, clamps filesystem statistics using data or realtime block limits, unlocks, and releases it.

## Dependencies
This file depends on mount, inode, transaction reservation, quota, and quota manager headers. It calls dquot lookup/release helpers, quota flag predicates, read-only/norecovery feature checks, and warning infrastructure.

## Integration Points
Mount code calls `xfs_qm_newmount` and later `xfs_qm_mount_quotas` if deferred. Superblock option handling feeds `m_qflags`. `statfs`/`statvfs` paths call `xfs_qm_statvfs` so project quota directory trees appear with project-limited capacity.

## Risks
Mount behavior differs for metadir and non-metadir filesystems; incorrect flag restoration can silently change quota enforcement. `statvfs` uses project dquot lookup by inode project id, so missing or stale dquots produce full-filesystem stats instead of limited stats. Realtime files choose `q_rtb` limits only for realtime/rt-inherit inodes, so flag mistakes affect reported capacity.

## Test/Build Signals
Useful signals include mounting quota filesystems read-only or with norecovery, mounting metadir filesystems without quota options, forcing quotacheck-required mounts, and checking `statfs` output inside project quota trees with data and realtime limits.
