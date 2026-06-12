# Research: sources/linux/fs/squashfs/dir.c

## Purpose
Implements directory iteration for SquashFS. It reads packed on-disk directory metadata and emits VFS directory entries, including synthetic `.` and `..` entries.

## Important APIs/Data Structures
- `squashfs_readdir()` is the `.iterate_shared` implementation in `squashfs_dir_ops`.
- `get_dir_index_using_offset()` uses long-directory indexes to seek near `ctx->pos`.
- `squashfs_filetype_table` maps SquashFS directory entry types to `DT_*` values.
- On-disk `squashfs_dir_header`, `squashfs_dir_entry`, and `squashfs_dir_index` are defined in `squashfs_fs.h`.

## Control Flow
Iteration emits `.` and `..` while `ctx->pos < 3`, translates external positions to internal directory offsets, optionally uses the directory index, then scans directory headers and entries. Each entry is read via `squashfs_read_metadata()`, validated for count/type/name length, and emitted with `dir_emit()`.

## Dependencies
Depends on VFS directory iteration, generic read dir helpers, file leases, and SquashFS inode private fields for directory table positions, parent inode, and index metadata.

## Integration Points
Directory inodes from `inode.c` set `inode->i_fop = &squashfs_dir_ops`. `namei.c` shares the same directory organization but uses it for lookup instead of listing.

## Risks
Corrupt directory counts, names, or types stop iteration and log an error while returning 0 to VFS. Position translation is subtle because `.` and `..` are synthetic and create a three-byte offset convention. Index read errors degrade to partial indexing rather than immediate failure.

## Test/Build Signals
`ls`, `find`, and repeated `readdir` seeks on SquashFS directories should produce stable ordering and correct file types. Corrupt directory images should not overrun `SQUASHFS_NAME_LEN` buffers.
