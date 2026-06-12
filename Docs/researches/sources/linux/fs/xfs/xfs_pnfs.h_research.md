# Research: sources/linux/fs/xfs/xfs_pnfs.h

## Purpose
`xfs_pnfs.h` declares XFS support hooks for block pNFS exports and provides a no-op layout-breaking fallback when block export operations are not enabled.

## Important APIs/Data Structures
When `CONFIG_EXPORTFS_BLOCK_OPS` is enabled, the header declares `xfs_fs_get_uuid`, `xfs_fs_map_blocks`, `xfs_fs_commit_blocks`, and `xfs_break_leased_layouts`. When disabled, only `xfs_break_leased_layouts` remains as an inline stub returning success. The APIs exchange VFS `inode`, `super_block`, `iomap`, and `iattr` structures with XFS internals.

## Control Flow
Export/pNFS server code can ask XFS for a device UUID, map file blocks for a client layout, commit client-written blocks, or break leased layouts before local operations remove mappings. Compile-time configuration selects real implementation versus stub.

## Dependencies
The declarations depend on VFS inode/superblock and iomap types. The implementation in `xfs_pnfs.c` depends on XFS inode locking, bmap/iomap, transactions, and pagecache invalidation.

## Integration Points
These functions are the bridge between XFS block mapping and the NFS pNFS block layout server. `xfs_break_leased_layouts` also integrates with local write/truncate paths that must recall client layouts before changing extents.

## Risks
Callers must honor locking contracts around `iolock` because `xfs_break_leased_layouts` can drop and reacquire locks, upgrading shared to exclusive. The config stub means non-export builds silently skip layout breaking, which is correct only because pNFS block layouts are unavailable.

## Test/Build Signals
Build signals come from `CONFIG_EXPORTFS_BLOCK_OPS` coverage and link resolution against `xfs_pnfs.c`. Runtime tests should exercise UUID export, read and write block mapping, layout recall retry on `-EWOULDBLOCK`, and commit behavior for unwritten extent conversion and size updates.
