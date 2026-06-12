# Research: sources/linux/fs/hpfs/namei.c

## Purpose
This file implements HPFS mutating inode operations for directories: create, mkdir, mknod, symlink, unlink, rmdir, and rename.

## Important APIs and Data Structures
`hpfs_dir_iops` publishes the directory inode operations. `hpfs_symlink_aops` reads symlink targets from EAs. Internal helpers build `struct hpfs_dirent` records, allocate fnodes/dnodes, update parent directory times, and write fnode metadata.

## Control Flow
Create-like operations validate names, lock the filesystem, allocate an fnode and sometimes a dnode, initialize a Linux inode, add a directory entry with `hpfs_add_dirent()`, fill the fnode, adjust ownership/mode EAs if needed, update parent times, and instantiate the dentry. Unlink and rmdir map the existing dirent, validate type and emptiness, remove the dirent, and drop link counts. Rename copies the old dirent, removes or overwrites the target, adds the new name when needed, removes the old entry, updates parent link counts for directories, and rewrites the fnode parent/name.

## Dependencies
The file depends on allocation helpers, dnode add/remove/search helpers, fnode mapping, inode initialization and writing, EA storage for symlinks and special metadata, name validation, and the global HPFS lock.

## Integration Points
`dir.c` uses `hpfs_dir_iops` for directory inodes. `inode.c` reads symlink EAs through `hpfs_symlink_aops`. File and directory deletion eventually frees fnodes through inode eviction.

## Risks
Special files and symlinks require writable EAs (`sb_eas >= 2`). Rename only accepts `RENAME_NOREPLACE` and rejects replacing directories, even empty ones. Directory mutations can fail with ENOSPC because deleting or balancing dnodes may require spare dnodes. Partial allocation paths must free newly allocated fnodes/dnodes.

## Test and Build Signals
Runtime signals include creating files/directories, symlinks, and device nodes with EA support; unlink/rmdir behavior including non-empty rejection; rename within and across directories; parent link-count updates; and ENOSPC rollback paths during directory-tree mutation.
