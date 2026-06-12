# Research: sources/linux/fs/erofs/dir.c

## Purpose
This file implements directory iteration for EROFS directories, including parsing packed sorted directory blocks and emitting entries through the VFS directory context.

## Important APIs/Data Structures
The exported file operations table is `erofs_dir_fops`. Core helpers are `erofs_readdir` and `erofs_fill_dentries`. It parses `struct erofs_dirent`, uses `struct erofs_buf` for directory block reads, and accounts for omitted dot entries through `EROFS_I(dir)->dot_omitted`.

## Control Flow
`erofs_readdir` walks from `ctx->pos` to directory size, optionally triggers readahead for large directories, reads the current directory block with `erofs_bread`, validates the first `nameoff`, rounds arbitrary positions to dirent boundaries, and calls `erofs_fill_dentries`. The fill helper derives each name length from the next dirent's name offset or trailing string length, validates bounds and name length, emits the dentry with a converted inode number and dtype, and advances `ctx->pos`. At EOF, omitted-dot directories synthesize `.`.

## Dependencies
The file depends on EROFS metadata read helpers, directory layout from `erofs_fs.h`, VFS directory emission, file readahead state, fatal signal checks, and ioctl helpers assigned to directory fops.

## Integration Points
`erofs_fill_inode` assigns `erofs_dir_fops` to directory inodes. Name lookup uses a separate binary-search path in `namei.c`, but both rely on the same on-disk dirent ordering and layout.

## Risks
Corrupt `nameoff`, invalid lengths, or names crossing block boundaries return `-EFSCORRUPTED`. Directory position encodes byte offsets in dirent arrays, so arbitrary seeks must be rounded safely. Omitted-dot handling adds one virtual entry after physical EOF.

## Test/Build Signals
Tests should list small and large directories, exercise readdir resume positions, omitted-dot directories, corrupted name offsets, excessive name lengths, signal interruption, and ioctl compatibility on directory files.
