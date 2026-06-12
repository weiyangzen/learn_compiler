# Research: sources/linux/fs/super.c

## Purpose
`super.c` implements core VFS superblock lifecycle management: allocation, lookup/reuse, active and temporary reference handling, mount tree acquisition, shutdown, remount/reconfigure, block-device holder callbacks, backing-device setup, and filesystem freeze/thaw. It is the central coordinator between filesystem types, `fs_context`, the global superblock lists, writeback, shrinkers, block devices, and security hooks.

## Important APIs/data structures
Key exported APIs include `sget_fc()`, `sget()`, `deactivate_super()`, `deactivate_locked_super()`, `generic_shutdown_super()`, `iterate_supers_type()`, `get_tree_nodev()`, `get_tree_single()`, `get_tree_keyed()`, `get_tree_bdev_flags()`, `get_tree_bdev()`, `vfs_get_tree()`, `kill_anon_super()`, `kill_block_super()`, `setup_bdev_super()`, `freeze_super()`, `thaw_super()`, and `sb_init_dio_done_wq()`. Major data includes the global `super_blocks` list, `sb_lock`, anonymous block-device `IDA`, per-superblock shrinker/LRU state, `s_umount`, `s_active`, `s_count`, `s_flags`, and `s_writers`.

## Control flow
Superblock creation starts in `alloc_super()`, which initializes locks, writers, LRU lists, shrinker state, namespace ownership, default operations, and active/passive references. `sget_fc()` and legacy `sget()` search existing superblocks under `sb_lock`; if a match is found, `grab_super()` waits for `SB_BORN` or death and tries to promote a temporary reference to an active one. If no match exists, a new superblock is published in a nascent state. `vfs_get_tree()` calls the filesystem `get_tree()` operation, validates `fc->root`, then publishes readiness with `super_wake(sb, SB_BORN)`.

Shutdown flows through `deactivate_super()` or `deactivate_locked_super()`. The last active reference invokes `fs->kill_sb()`, `generic_shutdown_super()`, shrinker/LRU teardown, filesystem reference release, and final passive reference release. `generic_shutdown_super()` performs fsnotify, dcache shrink, sync, inode eviction, security cleanup, fscrypt keyring destruction, BDI release, and `SB_DYING` notification.

Freeze proceeds through `SB_FREEZE_WRITE`, `SB_FREEZE_PAGEFAULT`, `SB_FREEZE_FS`, and `SB_FREEZE_COMPLETE`, with writer semaphores acquired per level and optional filesystem `freeze_fs()`. Thaw reverses this through `thaw_super_locked()` and optional `unfreeze_fs()`.

## Dependencies
This file depends on VFS mount and superblock types, `fs_context`, block-device APIs, writeback, fsnotify, security hooks, fscrypt, cgroup writeback, shrinkers, list LRUs, IDA allocation, backing devices, lockdep, and filesystem-provided `super_operations`.

## Integration points
Filesystem implementations call `get_tree_*()` helpers from their mount code and pair them with `kill_anon_super()` or `kill_block_super()`. Sync code uses `iterate_supers()`. Block layer holder operations call back into `fs_holder_ops` for mark-dead, sync, freeze, and thaw. Emergency SysRq paths use `emergency_remount()` and `emergency_thaw_all()`.

## Risks
The file is concurrency-sensitive. Misordered `SB_BORN`, `SB_DYING`, or `SB_DEAD` publication can expose partially initialized or freed superblocks. Refcount mistakes around `s_count` and `s_active` can leak or prematurely destroy superblocks. Freeze/thaw nesting must distinguish kernel, userspace, and exclusive owners correctly. Block-device paths must avoid lock inversions among `bd_holder_lock`, `open_mutex`, and `s_umount`.

## Test/build signals
Build coverage comes from core VFS and every filesystem using these helpers. Runtime signals include successful mounts/unmounts, remount read-only/read-write, sync, emergency remount/thaw, block-device removal, filesystem freeze/thaw, and shrinker activity. Lockdep, KASAN, and filesystem stress tests are important because most failures are races or lifetime bugs.
