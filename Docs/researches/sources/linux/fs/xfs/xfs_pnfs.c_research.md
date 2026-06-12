# Research: sources/linux/fs/xfs/xfs_pnfs.c

## Purpose
`xfs_pnfs.c` implements XFS block pNFS export support. It coordinates layout recalls, exports the filesystem UUID for device identity, maps file offsets to block layouts, allocates blocks for writable layouts, and commits client-written block ranges.

## Important APIs/Data Structures
Exported APIs are `xfs_break_leased_layouts`, `xfs_fs_get_uuid`, `xfs_fs_map_blocks`, and `xfs_fs_commit_blocks`. Important structures are VFS `inode`, XFS `xfs_inode`, `xfs_mount`, `xfs_bmbt_irec`, `iomap`, and `iattr`. Internal helpers are `xfs_fs_map_update_inode`, which strips SUID/SGID, updates timestamps, and sets preallocation, and `xfs_pnfs_validate_isize`, which verifies an extended size lands in allocated written storage.

## Control Flow
Layout breaking loops on `break_layout`; if the nonblocking attempt returns `-EWOULDBLOCK`, it drops the current XFS I/O lock, performs a blocking break, upgrades to exclusive I/O locking, and reports that it unlocked. UUID export validates the caller buffer size and copies `sb_uuid` plus its on-disk offset. Block mapping rejects shutdown, realtime inodes, and reflink inodes, locks out local I/O, flushes and invalidates pagecache, reads the bmap, optionally allocates direct-write blocks for write layouts, persists those allocations with a synchronous inode/log force, converts the bmap record to an iomap, and returns the mount generation. Commit invalidates cache over each returned map, converts unwritten extents, validates any size extension, updates inode timestamps/size in a synchronous transaction, and drops the I/O lock.

## Dependencies
The file depends on XFS mount, inode, transaction, bmap, iomap, and pNFS declarations, plus VFS layout lease and pagecache helpers. It uses `M_RES` transaction reservations, inode locks, `xfs_bmapi_read`, `xfs_iomap_write_direct`, `xfs_iomap_write_unwritten`, `xfs_bmbt_to_iomap`, and `xfs_log_force_inode`.

## Integration Points
This is the implementation behind `xfs_pnfs.h` when `CONFIG_EXPORTFS_BLOCK_OPS` is enabled. It integrates with NFS block layout export code, local XFS write/truncate paths through layout breaking, and mount growth through `mp->m_generation`, which lets clients refresh device geometry.

## Risks
Block layouts expose direct storage access to clients, so stale pagecache, delayed allocation, unwritten extents, reflink sharing, and realtime devices are explicitly constrained. Lock dropping in layout recall can surprise callers unless they track `did_unlock` and updated `iolock`. Size extension commit must not point beyond valid written extents; otherwise clients could expose holes or unwritten data as file size.

## Test/Build Signals
Build signals depend on `CONFIG_EXPORTFS_BLOCK_OPS`, iomap types, and NFS layout helpers. Runtime validation should include read and write layout mapping, allocation persistence across crash recovery, pagecache invalidation before and after client I/O, rejection of realtime/reflink files, size extension validation failures, and layout recall lock-upgrade behavior.
