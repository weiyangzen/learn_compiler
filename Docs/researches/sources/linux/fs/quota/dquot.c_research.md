# Research: sources/linux/fs/quota/dquot.c

## Purpose
`dquot.c` is the generic VFS disk-quota engine. It registers quota formats, manages in-memory `struct dquot` lifetime, attaches quota references to inodes, enforces block and inode limits, writes dirty quota state, and provides the generic `dquot_operations` and `quotactl_ops` used by filesystems that rely on VFS quota files or hidden system quota files.

## Important APIs/data structures
Key exported APIs include `dqget`, `dqput`, `dqgrab`, `dquot_initialize`, `dquot_drop`, `__dquot_alloc_space`, `__dquot_free_space`, `dquot_alloc_inode`, `dquot_free_inode`, `dquot_transfer`, `dquot_load_quota_inode`, `dquot_disable`, `dquot_get_dqblk`, `dquot_set_dqblk`, `dquot_get_state`, and `dquot_set_dqinfo`. The central state is `struct dquot`, `struct mem_dqblk`, `struct mem_dqinfo`, per-superblock `struct quota_info`, global `dqstats`, the `dquot_hash` table, and lists for in-use, free, releasing, and dirty dquots. The file defines `dquot_operations` and `dquot_quotactl_sysfile_ops`.

## Control flow
Quota format modules call `register_quota_format`; `dquot_load_quota_inode` marks the quota inode `S_NOQUOTA`, validates the format, reads file info, enables quota state flags, and calls `add_dquot_ref` to initialize writable inodes. `dqget` looks up or allocates a dquot, waits for any release path, and calls `acquire_dquot` to read or instantiate on-disk state. Allocation and free paths update inode byte counters and every attached dquot under inode and dquot locks, then dirty dquots and flush warnings. `dqput` moves the last reference to a releasing list; delayed work waits for SRCU readers, writes dirty state, releases on-disk records, and moves the object to the free cache. Quota-off drops inode references, invalidates remaining dquots, writes info, frees format-private state, and cleans quota inodes.

## Dependencies
The file depends on VFS inode/superblock locking, `quotaops.h`, quota format callbacks, security hooks, fsnotify/accounting helpers, shrinker infrastructure, sysctl registration, SRCU, workqueues, slab allocation, and optional warning printing. It calls filesystem `quota_read`/`quota_write` through format implementations rather than directly for most dquot I/O.

## Integration points
Filesystems install `dq_op`, `s_qcop`, `s_quota_types`, and `get_dquots` hooks to use this engine. Generic file open can call `dquot_file_open`; inode write paths call quotaops wrappers that land in the allocation/free helpers. The syscall bridge in `quota.c` invokes `dquot_quotactl_sysfile_ops` for hidden quota files and filesystem-specific `quotactl_ops` otherwise. Format modules `quota_v1.c` and `quota_v2.c` register callbacks consumed here.

## Risks
The main risks are lock ordering regressions, races between quotaon/quotaoff and inode pointer initialization, dirty-list corruption, stale dquot references after SRCU-protected pointer removal, and quota-file recursion if `S_NOQUOTA` handling changes. Limit enforcement is sensitive to grace-time updates, root-squash semantics for old quota format, and reservation accounting. Error paths often continue dirty writeback or cleanup to avoid leaks, so partial failures can leave quotas out of sync and rely on diagnostics.

## Test/build signals
Build coverage comes from `CONFIG_QUOTA`, quota format modules, sysctl registration at `fs_initcall(dquot_init)`, and exported symbols used across filesystems. Runtime signals include `/proc/sys/fs/quota/*` counters, quota warning netlink events, quota-on/off smoke tests, inode create/write/chown/delete tests under user/group/project quotas, remount suspend/resume tests, and writeback under memory pressure to exercise the shrinker and delayed release work.
