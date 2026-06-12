# Research: sources/linux/fs/ramfs/inode.c

## Purpose
`inode.c` implements ramfs mount setup, inode creation, directory operations, mount option parsing, and filesystem registration. Ramfs stores file data entirely in the VFS page cache and uses simple VFS helpers for most namespace operations.

## Important APIs/data structures
Important structures are `struct ramfs_mount_opts`, `struct ramfs_fs_info`, `ramfs_ops`, `ramfs_dir_inode_operations`, `ramfs_fs_parameters`, `ramfs_context_ops`, and `ramfs_fs_type`. Important functions include `ramfs_get_inode`, `ramfs_mknod`, `ramfs_mkdir`, `ramfs_create`, `ramfs_symlink`, `ramfs_tmpfile`, `ramfs_parse_param`, `ramfs_fill_super`, `ramfs_init_fs_context`, and `ramfs_kill_sb`.

## Control flow
Mount setup allocates `ramfs_fs_info`, parses the optional octal `mode=` parameter, and calls `get_tree_nodev`. `ramfs_fill_super` initializes superblock limits, magic, operations, dentry flags, and root inode. File creation paths allocate a new inode, initialize owner/security, attach it to the dentry, and update directory timestamps. `ramfs_get_inode` chooses operations by file type: regular files get the file operation tables from the selected MMU/no-MMU file implementation, directories get simple directory operations, symlinks use page symlink ops, and specials use `init_special_inode`.

## Dependencies
The file depends on VFS superblock, inode, dentry, fs_context, parser, security, simple directory, symlink, and page-cache helpers. It depends on `ram_aops` from ramfs support headers and on `internal.h` for file operation declarations.

## Integration points
The Makefile links this with either `file-mmu.c` or `file-nommu.c`. The filesystem is registered at `fs_initcall(init_ramfs_fs)` under name `"ramfs"` and supports user-namespace mounts via `FS_USERNS_MOUNT`.

## Risks
Ramfs has no inherent size limit, so memory exhaustion is a known operational risk. Security initialization failures must release newly allocated inodes. Mount-option compatibility intentionally ignores unknown options, which can hide user mistakes but preserves historical tmpfs-substitute behavior. The root and directory link counts must remain consistent with simple VFS operations.

## Test/build signals
Runtime signals include mounting ramfs with default and custom `mode=`, creating/removing files, directories, symlinks, tmpfiles, specials, checking `/proc/mounts` option output, and unmount cleanup. Build signals are successful linkage with either file operation implementation.
