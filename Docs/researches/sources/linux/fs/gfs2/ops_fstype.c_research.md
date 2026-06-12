# Research: sources/linux/fs/gfs2/ops_fstype.c

## Purpose
`ops_fstype.c` implements GFS2 filesystem type operations, mount context parsing, superblock initialization, locking-protocol mount, journal/statfs/quota inode setup, kernel thread startup, remount/reconfigure handling, metadata filesystem mounting, and superblock teardown.

## Important APIs/Data Structures
- `gfs2_fs_type` and `gfs2meta_fs_type`: filesystem type registrations consumed by module init.
- `gfs2_fill_super`: main block-device mount path.
- `gfs2_get_tree` and `gfs2_meta_get_tree`: VFS fs_context get-tree implementations for normal and metadata mounts.
- `gfs2_parse_param` and `gfs2_reconfigure`: mount option parsing and remount updates.
- `init_sbd`/`free_sbd`: allocate and initialize `struct gfs2_sbd` and its locks, lists, atomics, waitqueues, and per-cpu stats.
- `init_locking`, `gfs2_lm_mount`, `gfs2_lm_unmount`: lock-manager setup and teardown.
- `init_journal`, `init_statfs`, `init_inodes`, `init_per_node`: load hidden system inodes and journal descriptors.
- `init_threads`/`gfs2_destroy_threads`: start and stop `gfs2_logd` and `gfs2_quotad`.

## Control Flow
Mount begins with `gfs2_init_fs_context`, which supplies default arguments and parser operations. `gfs2_get_tree` mounts the block device via `gfs2_fill_super`. The fill path allocates `sdp`, applies mount flags, installs superblock ops/export/quota ops, creates the metadata address-space inode, reads names from options or disk, creates per-filesystem workqueues/debug/sysfs state, joins the lock manager, takes mount/live/rename/freeze glocks, reads the real superblock under the superblock glock, waits for a journal ID if needed, loads journal/rindex/quota/per-node files, initializes statfs, starts log/quota threads for writable mounts, acquires the freeze lock, and optionally makes the filesystem read-write.

Journal initialization scans the journal index, validates the selected journal, maps its extents, initializes statfs inodes before recovery, performs first-mounter recovery of all journals or local journal recovery, and marks the journal checked. First mounter completion calls `gfs2_others_may_mount`, which invokes the lock-manager `lm_first_done` hook and sends a uevent.

Error paths unwind in reverse using `UNDO` calls and cleanup labels. Teardown in `gfs2_kill_sb` flushes the log, drops root/master dentries, shrinks dcache, cooperatively evicts inodes, marks kill state, flushes delete work, destroys the delete workqueue, and kills the block superblock.

## Dependencies
The file uses Linux fs_context, block-device, kthread, mount, path lookup, quotaops, backing-dev, and lockdep APIs. It depends on GFS2 bmap, glock, glops, inode, recovery, resource group, super, sysfs, util, log, quota, dir, metadata I/O, trace, and log-operation interfaces.

## Integration Points
- Selects `nolock_ops` or `gfs2_dlm_ops` based on `lockproto`.
- Starts `gfs2_logd` from `log.c` and `gfs2_quotad` from `quota.c`.
- Calls recovery functions for first mount and local journal recovery.
- Installs `gfs2_quotactl_ops` from `quota.c` into `sb->s_qcop`.
- Initializes hidden inodes used by quota, statfs, journal, resource group, and per-node subsystems.
- `gfs2meta` mounts reuse an existing normal GFS2 superblock and expose `sd_master_dir`.

## Risks
- Mount unwind is complex; each setup stage must have a matching cleanup and tolerate partially initialized state.
- Lock-protocol, locktable, hostdata, spectator, localflocks, and meta mode cannot be safely changed on remount.
- Spectator mounts force read-only and skip per-node writable setup, which affects recovery and quota/statfs behavior.
- First-mounter recovery gates other nodes; failures before `gfs2_others_may_mount` can block clustered mounts.
- Journal ID assignment can be asynchronous with DLM lockspace ops, requiring `wait_on_journal`.

## Test/Build Signals
- Mount tests should cover `lock_nolock`, `lock_dlm`, spectator, meta mount, read-only, read-write, and remount transitions.
- Invalid superblock, block size, lock protocol, and mount option values should fail with explicit errors.
- First-mounter logs should show journal recovery followed by `first mount done, others may mount`.
- Unmount should stop log/quota threads and avoid leftover workqueue or inode eviction warnings.
