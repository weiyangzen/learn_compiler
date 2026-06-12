# Research: sources/linux/fs/squashfs/inode.c

## Purpose
Reads SquashFS on-disk inodes from compressed metadata and initializes VFS inode objects for regular files, directories, symlinks, devices, FIFOs, and sockets.

## Important APIs/Data Structures
- `squashfs_iget()` wraps `iget_locked()` and calls `squashfs_read_inode()` for new inodes.
- `squashfs_read_inode()` parses the type-specific inode union.
- `squashfs_new_inode()` fills common ownership, mode, and timestamps.
- `squashfs_inode_ops` supplies xattr listing for non-directory extended inodes.
- `struct squashfs_inode_info` stores SquashFS-specific block, fragment, directory-index, xattr, and parent fields.

## Control Flow
`SQUASHFS_MKINODE` references are split into metadata block and offset, then the base inode is read. The inode type selects a case that reads the full type-specific structure, validates sizes/fragments, sets VFS mode and ops, and records private fields needed by later reads or lookups. If an xattr id is present and xattrs are mounted, it resolves xattr location/count/size.

## Dependencies
Depends on metadata reads, id lookup, fragment lookup, xattr lookup, and operation tables from file, dir, symlink, and namei code. Uses many on-disk structures from `squashfs_fs.h`.

## Integration Points
Called from root creation in `super.c`, directory lookup in `namei.c`, and export filehandle resolution in `export.c`. The operation tables it assigns determine later file, directory, symlink, and xattr behavior.

## Risks
Malformed inode types, file sizes, fragments, ids, or xattr ids fail inode creation. Base inode mode must not already include file type bits. Symlinks larger than one page are rejected. Fragmented files with block-aligned sizes are considered invalid.

## Test/Build Signals
Mount images containing all inode types, extended inode variants, xattrs, fragments, and large files. `stat`, `readlink`, device node inspection, and directory traversal exercise the assigned operation tables.
