# Research: sources/linux/fs/ufs/ialloc.c

## Purpose
`ialloc.c` implements UFS inode allocation and freeing, including inode bitmap updates, cylinder-group summary accounting, and UFS2 lazy inode table initialization.

## Important APIs/Data Structures
- `ufs_free_inode()` clears an inode bit and updates free-inode/directory counters.
- `ufs_new_inode()` selects a cylinder group and free inode bit, initializes the VFS and UFS private inode, and inserts the inode into the inode cache.
- `ufs2_init_inodes_chunk()` zeroes the next uninitialized UFS2 inode chunk and advances `cg_initediblk`.
- `struct ufs_cg_private_info`, `struct ufs_cylinder_group`, `struct ufs_inode_info`, and superblock summary counters are central.

## Control Flow
Freeing locks `s_lock`, validates inode number, loads the cylinder group, validates magic, clears the inode-used bit, updates rotor and free counts, decrements directory counts for directories, marks metadata dirty, optionally syncs, and marks the superblock dirty.

Allocation rejects deleted parent directories, creates a VFS inode, locks `s_lock`, first tries the parent's cylinder group, then quadratic rehash, then linear search for free inodes. It finds a clear bit from the inode rotor, sets it, initializes UFS2 inode chunks if needed, updates summaries, initializes owner/timestamps/private fields, inserts the inode locked, marks it dirty, and writes UFS2 birth time directly to disk.

## Dependencies
This file depends on `ufs_load_cylinder()` from `cylinder.c`, UFS geometry/bitmap/endian helpers, VFS inode allocation APIs, buffer-head I/O, and UFS dirty-superblock handling.

## Integration Points
UFS namei code calls `ufs_new_inode()` during create/mkdir/mknod/symlink. `inode.c` calls `ufs_free_inode()` from eviction after deleted inode data has been truncated and the inode has been cleared.

## Risks
Bitmap and summary counts must stay synchronized across cylinder group, total, and superblock cylinder-summary copies. Failure after setting a bitmap bit but before successful inode insertion can leak or require cleanup through bad inode eviction paths. UFS2 birth-time setup reads and writes the inode block outside the normal writeback path.

## Test/Build Signals
Tests should allocate/free many files and directories across cylinder groups, exercise parent group exhaustion, UFS2 chunk initialization, synchronous mounts, and error injection for cylinder group or inode block reads. Build signals include UFS2 and non-UFS2 inode format compilation.

