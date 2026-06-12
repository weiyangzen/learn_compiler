# Research: sources/linux/fs/orangefs/orangefs-mod.c

## Purpose
This file provides OrangeFS module initialization, module exit, global state definitions, filesystem registration, request queue and in-progress hash table setup, and purge handling for in-progress operations.

## Important APIs and Data Structures
Important globals include `orangefs_stats`, `hash_table_size`, `orangefs_gossip_debug_mask`, `op_timeout_secs`, `slot_timeout_secs`, cache timeout globals, `orangefs_request_mutex`, `orangefs_htable_ops_in_progress`, `orangefs_htable_ops_in_progress_lock`, `orangefs_request_list`, `orangefs_request_list_lock`, and `orangefs_request_list_waitq`. Important functions are `orangefs_init()`, `orangefs_exit()`, and `purge_inprogress_ops()`. The filesystem type is registered as `.name = "pvfs2"`.

## Control Flow
Module init clamps negative timeout parameters, initializes the operation cache, inode cache, in-progress hash table, fsid key table, debug help string, debugfs, sysfs, request device, and finally registers the `pvfs2` filesystem. Each failure path unwinds previously initialized subsystems in reverse order. Module exit unregisters the filesystem, removes debugfs/sysfs, finalizes fsid keys and device state, asserts request and in-progress lists are empty, finalizes caches, frees the hash table, and logs unload. `purge_inprogress_ops()` walks each hash bucket and marks all operations purged, waking waiters through `set_op_state_purged()`.

## Dependencies
The file depends on protocol and shared OrangeFS declarations, debugfs/sysfs interfaces, device initialization, inode/op cache initialization, superblock/fs-context callbacks, fsid key table helpers, and waitqueue/device cleanup behavior.

## Integration Points
This is the lifecycle root for the OrangeFS module. The request-device implementation uses the request list and in-progress hash defined here. VFS mount uses `orangefs_init_fs_context()` and `orangefs_kill_sb()` through the registered filesystem type. Sysfs and debugfs expose globals initialized here.

## Risks
Initialization ordering is critical because later subsystems rely on earlier globals and caches. Failure unwinds must match the init order to avoid leaks or use-after-free. Exit uses `BUG_ON()` if request queues are not empty, so all daemon/request paths must quiesce before unload. `hash_table_size` is a module parameter and affects allocation and tag hashing.

## Test and Build Signals
Build requires all declared OrangeFS subsystem entry points. Runtime tests should cover module load/unload, load failure injection for each init stage, filesystem registration as `pvfs2`, sysfs/debugfs/device creation, daemon crash purge behavior, timeout module parameters, and empty request queues at unload.
