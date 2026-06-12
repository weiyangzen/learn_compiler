# Research: sources/linux/fs/squashfs/namei.c

## Purpose
Implements filename lookup inside SquashFS directories. It scans sorted packed directory metadata, using optional directory indexes to skip near the target name.

## Important APIs/Data Structures
- `squashfs_lookup()` is the VFS `.lookup` implementation in `squashfs_dir_inode_ops`.
- `get_dir_index_using_name()` scans long-directory index entries.
- Uses `squashfs_dir_header`, `squashfs_dir_entry`, and `squashfs_dir_index` on-disk records.

## Control Flow
Lookup validates name length, uses the directory index to select a metadata block and logical starting position, then scans directory headers and entries. Since entries are sorted, it can stop when the first character exceeds the target's first character. On exact match it builds the SquashFS inode reference and calls `squashfs_iget()`, then returns `d_splice_alias()`.

## Dependencies
Depends on VFS dcache lookup APIs, metadata reads, private directory inode fields, xattr handler declaration for inode ops, and inode instantiation from `inode.c`.

## Integration Points
Directory inodes created by `inode.c` assign `squashfs_dir_inode_ops`. `dir.c` uses the same directory layout for iteration, while this file performs lookup for pathname resolution.

## Risks
Name length, directory count, and entry size checks prevent buffer overflow on corrupt images. The early first-character stop relies on sorted directory entries. Directory index read failures degrade to scanning from the best available position.

## Test/Build Signals
Path lookup tests should cover short and long directories, missing names, max-length names, and names around directory-index boundaries. Corrupt entries should return errors rather than invalid dentries.
