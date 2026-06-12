# Research: sources/linux/fs/hfs/hfs_fs.h

## Purpose
Defines the main private HFS filesystem state, per-inode state, exported cross-file APIs, time conversion helpers, and block-read convenience macro.

## Important APIs/Data Structures
`struct hfs_inode_info` embeds VFS inode plus fork extents, resource fork pointer, directory iterator list, locks, cached extents, open count, flags, and timezone offset. `struct hfs_sb_info` stores MDB buffers, bitmap, catalog/extents B-trees, counters, mount options, NLS tables, delayed MDB work, and allocation geometry. The header declares catalog, extent, inode, MDB, partition, string, translation, directory, and xattr APIs. It also defines `HFS_I()`, `HFS_SB()`, HFS dirty flags, and Mac/Unix time conversion helpers.

## Control Flow
No direct runtime control flow, but it defines shared contracts: superblock mount fills `hfs_sb_info`; inode creation/read fills `hfs_inode_info`; mutation sets dirty flags and schedules MDB writeback; helpers convert on-disk timestamps through `sys_tz`.

## Dependencies
Includes Linux VFS, buffer-head, mutex, workqueue, uaccess, byteorder, and `hfs.h`. Depends on raw HFS definitions from `hfs_common.h`.

## Integration Points
Included by almost every HFS source file. It is the central API boundary between VFS operations, B-tree code, allocation, mount logic, and encoding helpers.

## Risks
Global mutable state is exposed broadly. Time conversion depends on current system timezone and has special 32-bit Mac timestamp wrap behavior. Dirty flags require disciplined use to avoid lost bitmap or MDB updates.

## Test/Build Signals
Build-wide compile health is the main signal. Runtime verification includes mount option propagation, timestamp round trips, dirty MDB flushing, and correct inode/superblock counter persistence.
