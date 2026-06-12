# Research: sources/linux/fs/gfs2/super.c

## Purpose
`super.c` implements GFS2 superblock operations and mount-lifetime behavior: journal index cleanup, read-write/read-only transitions, statfs accounting, freeze/thaw, inode writeback/dirtying/eviction, mount option display, and inode slab allocation.

## Important APIs/data structures
The file exports `gfs2_super_ops`, `gfs2_jindex_free`, `gfs2_jdesc_find`, `gfs2_jdesc_check`, `gfs2_make_fs_rw`, `gfs2_make_fs_ro`, statfs conversion/sync helpers, `gfs2_dinode_out`, `gfs2_freeze_func`, `free_local_statfs_inodes`, and `find_local_statfs_inode`. `enum evict_behavior` drives zero-link inode eviction decisions. `struct lfcc` records temporary journal glock holders during freeze checks.

## Control flow
Read-write transition invalidates journal metadata, verifies the local log sequence, initializes quotas, and marks the journal live. Read-only/unmount flow stops recovery, waits for journal recovery and withdraw work, flushes delete work, quota, statfs, and the log, then releases system inodes, glocks, rgrps, journal index entries, debugfs, sysfs, and the superblock object.

Statfs reads combine master and local statfs deltas or, in slow mode, asynchronously lock each rgrp and count bitmap states. Freeze first uses VFS freezing, then locks all journal glocks, upgrades the freeze glock, and verifies every journal head is clean; thaw reacquires the shared freeze glock and unfreezes VFS state. Eviction distinguishes linked inodes, unlinked inodes this node may delete, and deferred delete cases under memory pressure or remote iopen contention.

## Dependencies
This file depends on GFS2 glocks, log, recovery, quota, rgrp, xattr, inode, directory, metadata I/O, sysfs, and transaction APIs. It also uses VFS super operations, writeback control, statfs, freeze holder APIs, buffer heads, wait queues, kthreads, and Linux inode lifecycle helpers.

## Integration points
`gfs2_super_ops` is the VFS integration surface. `gfs2_put_super` coordinates with sysfs removal, debugfs, glock hash cleanup, rgrp cleanup, and journal index freeing. Eviction calls into xattr deallocation, directory deallocation, file deallocation, dinode deallocation, and rgrp block type checks. Statfs integrates local per-journal statfs inodes with master statfs data.

## Risks
Unmount and withdraw ordering is delicate because log flushing, quota cleanup, freeze locks, and DLM callbacks all interact. Eviction must verify the dinode bitmap state before reading an unlinked inode block; doing this out of order can race inode recreation. Memory-pressure paths avoid DLM calls and defer deletion, so regressions can deadlock reclaim. The source snapshot includes duplicated declarations and returns, including a duplicate `struct gfs2_statfs_change_host *l_sc` in `gfs2_statfs_change` and a repeated `return inode_generic_drop(inode);`, which are build/review signals.

## Test/build signals
Build with `CONFIG_GFS2_FS` should catch duplicate declarations. Runtime signals include clean mount/unmount, remount read-only/read-write, `statfs` fast and slow modes, filesystem freeze/thaw, dirty inode writeback, remote unlink eviction, and spectator/journal-clean checks. Lockdep and recovery tests are especially valuable around freeze and evict paths.
