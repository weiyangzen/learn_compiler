# Research: sources/linux/fs/freevxfs/vxfs_lookup.c

## Purpose
This file implements VxFS directory lookup and readdir support. It scans VxFS directory records, maps names to inode numbers, and emits directory entries to the VFS.

## Important APIs/Data Structures
The exported operation tables are `vxfs_dir_inode_ops` and `vxfs_dir_operations`. Internal helpers include `vxfs_find_entry()`, `vxfs_inode_by_name()`, `vxfs_lookup()`, and `vxfs_readdir()`. It uses `struct vxfs_dirblk`, `struct vxfs_direct`, `struct dir_context`, and VxFS directory sizing macros.

## Control Flow
Lookup checks the requested name length, scans directory pages with `vxfs_find_entry()`, compares record name length and bytes, extracts the inode number, and calls `vxfs_iget()` before returning through `d_splice_alias()`.

Readdir emits `.` and `..` first, then scans from `ctx->pos`, skips directory-block overhead, advances by record length, ignores empty inode records, and calls `dir_emit()` with `DT_UNKNOWN`. If userspace output fills, it rewinds to the current record and stores a position with low-bit tagging.

## Dependencies
Dependencies include page-cache reads via `vxfs_get_page()`, endian helpers, inode loading via `vxfs_iget()`, and generic VFS directory helpers such as `generic_file_llseek`, `generic_read_dir`, and `generic_setlease`.

## Integration Points
`vxfs_inode.c` assigns these operation tables to directory inodes. Normal path lookup and `getdents` style syscalls enter this code through VFS directory operations.

## Risks
Malformed directory entries can cause early block skips or bad iteration. `d_reclen` zero forces an advance to the next filesystem block, limiting infinite loops. Directory entry types are emitted as `DT_UNKNOWN`, so callers may need stat calls for type information.

## Test/Build Signals
Runtime signals include successful root directory listing, path component lookup, enforcement of `VXFS_NAMELEN`, correct `..` inode emission from `vii_dotdot`, and stable `ctx->pos` behavior across partial readdir calls.
