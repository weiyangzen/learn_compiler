# Research: sources/linux/fs/zonefs/super.c

## Purpose
This file implements zonefs superblock, mount, directory, inode, zone discovery, error recovery, filesystem registration, and module lifecycle logic. It reads the on-disk zonefs superblock, reports device zones, creates `cnv` and `seq` directories and zone files, and manages zone state after I/O errors.

## Important APIs and Data Structures
- `struct zonefs_sb_info` is allocated and initialized as `sb->s_fs_info`.
- `struct zonefs_zone_data` stores temporary zone report state during mount.
- `zonefs_inode_zone_mgmt`, `zonefs_i_size_write`, `zonefs_update_stats`, `zonefs_inode_account_active`, and `__zonefs_io_error` are exported to file operations.
- `zonefs_dir_inode_operations` and `zonefs_dir_operations` implement lookup and readdir.
- `zonefs_type` registers the filesystem with fs context operations.

## Control Flow
Mounting starts with `zonefs_init_fs_context`, parses mount options, and calls `zonefs_fill_super` through `get_tree_bdev`. Fill-super verifies the device is zoned, allocates super info, sets block size to zone write granularity, reads and validates the on-disk superblock checksum/features, reports all zones, initializes conventional and sequential zone groups, creates the root inode, pins group directory inodes, and registers sysfs.

Lookup resolves either root child directories (`cnv`/`seq`) or numeric zone file names. Readdir emits the fixed directory layout. Zone file inodes are synthesized from in-memory zone descriptors and updated for offline/read-only mode. Error recovery reports the zone, compares inode size to hardware write pointer/capacity, applies mount-option policy, updates mode, inode size, write pointer offset, and active accounting.

## Dependencies
The file depends on Linux fs context, block zoned reporting/management, crc32, inode caches, VFS directory operations, quota transfer, sysfs registration, tracepoint definition, and zonefs shared structures. It assumes a formatted zonefs superblock at block 0.

## Integration Points
`file.c` calls exported helpers for zone management, stats, size updates, active accounting, and I/O error recovery. `sysfs.c` registers per-superblock counters. `trace.h` tracepoints are instantiated here with `CREATE_TRACE_POINTS`. Kbuild links this file with file and sysfs objects.

## Risks
Mount correctness depends on accurate zone reports and feature validation. Aggregated conventional zones overwrite the first reported zone length/capacity and must propagate bad conditions correctly. Error handling has policy-dependent behavior that can hide garbage data, disable writes, mark zones offline, or remount read-only. Cleanup paths must release group inode refs, sysfs kobjects, zone arrays, and super info without ordering bugs.

## Test and Build Signals
Build signals include fs context API, tracepoint generation, and CRC32 availability. Runtime tests should cover bad superblock magic/checksum/features, UID/GID/permission features, zone aggregation, read-only/offline zones, mount options, lookup/readdir naming, statfs accounting, remount option changes, sysfs registration, and module init/exit.
