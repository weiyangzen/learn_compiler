# Research: sources/linux/fs/qnx6/namei.c

## Purpose
`namei.c` implements VFS lookup for QNX6 directories.

## Important APIs/Data Structures
The single exported operation is `qnx6_lookup()`. It uses dentry names, `qnx6_find_ino()`, and `qnx6_iget()` to translate a pathname component into a VFS inode.

## Control Flow
`qnx6_lookup()` rejects names longer than `QNX6_LONG_NAME_MAX`, asks `qnx6_find_ino()` to scan the directory, loads the inode when a number is found, logs debug information on iget errors or misses, and returns `d_splice_alias()` for normal VFS alias handling.

## Dependencies
The file depends on the shared QNX6 header, directory search implementation from `dir.c`, and inode loading from `inode.c`.

## Integration Points
`qnx6_dir_inode_operations` in `dir.c` installs this lookup function. The function must remain consistent with directory iteration rules for short and long names because both are resolved by `qnx6_find_ino()`.

## Risks
Errors from `qnx6_iget()` are only logged with `pr_debug()` before passing the error pointer into alias handling behavior, so lookup behavior for corrupt inode references relies on VFS conventions. Names at the maximum boundary need coverage because too-long names are rejected before directory scanning.

## Test/Build Signals
Runtime signals include successful lookup of short and long QNX6 names, `-ENAMETOOLONG` for oversized names, negative dentries for missing names, and correct alias handling for loaded inodes.
