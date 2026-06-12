# Research: sources/linux/fs/ufs/namei.c

## Purpose
This file implements UFS directory inode operations for Linux VFS name handling: lookup, create, mknod, symlink, hard link, mkdir, unlink, rmdir, and rename. It is the bridge between VFS dentries/inodes and the UFS directory-entry helpers declared in `ufs.h`.

## Important APIs/Data Structures
`ufs_dir_inode_operations` exports the VFS operation table. `ufs_add_nondir()` is the common helper for non-directory creations; it adds a directory entry, instantiates the dentry on success, and drops/discards the new inode on failure. The code uses `struct dentry`, `struct inode`, `struct folio`, and on-disk `struct ufs_dir_entry` records obtained from directory helpers.

## Control Flow
Lookup rejects names longer than `UFS_MAXNAMLEN`, resolves an inode number with `ufs_inode_by_name()`, loads it through `ufs_iget()`, and returns through `d_splice_alias()`. Create and mknod allocate with `ufs_new_inode()`, initialize inode operations or special-device metadata, mark dirty state, then call `ufs_add_nondir()`. Symlink chooses fast in-inode storage when the target length fits `s_maxsymlinklen`; otherwise it sets page-symlink operations and writes through `page_symlink()`.

Directory creation increments the parent link count before allocation, initializes directory operations, creates `.` and `..` via `ufs_make_empty()`, then links the new directory into the parent. Unlink finds and deletes the directory entry and decrements the target link count. Rmdir only delegates to unlink after `ufs_empty_dir()` succeeds, then adjusts the removed directory and parent link counts. Rename locates the old entry, optionally finds the old directory's `..`, replaces or adds the new entry, updates ctime/link counts, deletes the old entry, and rewrites `..` when a directory moves across parents.

## Dependencies
The file depends on VFS primitives from `<linux/fs.h>` and time helpers from `<linux/time.h>`. Its UFS-specific dependencies are `ufs_new_inode()`, `ufs_iget()`, directory-entry helpers, file/dir operation tables, `ufs_aops`, and device encoding helpers declared in `ufs.h` and `util.h`.

## Integration Points
`ufs_dir_inode_operations` is installed on directory inodes, making these callbacks the VFS entry points for namespace mutations on UFS. It also coordinates with inode allocation/freeing, directory page-cache manipulation, special inode device encoding, and superblock symlink limits.

## Risks
Rename is the highest-risk path because it combines two directory entries, optional replacement, directory emptiness checks, `..` rewrites, folio mappings, and link-count balancing. Failure paths rely on exact pairing of `inode_inc_link_count()`, `inode_dec_link_count()`, `ihold()`, `iput()`, and `discard_new_inode()`. Fast symlink storage depends on `s_maxsymlinklen` being bounded correctly by mount-time validation.

## Test/Build Signals
Build coverage comes from compiling UFS with VFS prototypes matching the current kernel interfaces. Runtime signals include creating/removing files, directories, symlinks, hard links, device nodes, cross-directory renames, and replacement renames on mounted UFS images, especially with both fast and slow symlinks.
