# Research: sources/linux/fs/udf/namei.c

## Purpose
`namei.c` implements UDF directory namespace operations: lookup, create, tmpfile, mknod, mkdir, rmdir, unlink, symlink, hard link, rename, and NFS export file-handle conversion. It is the VFS-facing directory mutation layer for UDF.

## Important APIs/Data Structures
- `udf_dir_inode_operations` exposes VFS inode operations for directories.
- `udf_export_ops` implements file-handle encoding/decoding and parent lookup for export users.
- `struct udf_fileident_iter` is the key directory-entry cursor; this file relies on iterator helpers declared in `udfdecl.h`.
- `udf_fiiter_find_entry()` searches a directory, converting CS0 names via `udf_get_filename()`.
- `udf_fiiter_add_entry()` creates or reuses a `fileIdentDesc`, converts names via `udf_put_filename()`, grows directories, and expands AD-in-ICB directories when needed.
- `udf_add_fid_counter()` updates LVID file and directory counters under `s_alloc_mutex`.

## Control Flow
Lookup validates name length, scans directory entries with `udf_fiiter_find_entry()`, skips deleted/hidden entries unless mount flags allow them, maps the found ICB address through `udf_iget()`, and returns `d_splice_alias()`.

Creation-like operations allocate an inode with `udf_new_inode()`, set file/symlink/dir/special inode operations, add a directory entry, write the child ICB address and unique id into the FID, update directory timestamps, update LVID counters, and instantiate the dentry.

Directory creation first creates the child directory's parent FID, then adds the child entry in the parent directory and adjusts link counts. Removal and unlink verify that the FID target maps to the VFS inode before marking the FID deleted and adjusting link counts/counters. Rename validates source and target, handles directory replacement and `..` updates, writes the target entry, then refinds and deletes the old entry because allocation can move entries.

Symlink creation encodes each path component as UDF `pathComponent` records, either inline or in an allocated block. NFS export operations translate between `kernel_lb_addr` and `fid->udf` fields.

## Dependencies
This file depends on UDF directory iterator helpers, inode allocation, block allocation, extent helpers, filename conversion, UDF private inode state, LVID helpers from `super.c`, and standard VFS dentry/inode operations.

## Integration Points
`udf_lookup()` and `udf_dir_inode_operations` are wired into directory inodes by UDF inode loading code. Symlinks integrate with `udf_symlink_aops` from `symlink.c`. All namespace mutations rely on allocation and extent helpers from inode/balloc code and on superblock LVID state for file and directory counts.

## Risks
Directory entries can straddle blocks and may be inline in the inode, making iterator correctness critical. `udf_expand_dir_adinicb()` moves inline directory data to an external block and must fix FID tag locations afterward. Rename has several link-count and parent-entry consistency paths; failed refind after target allocation is logged as filesystem corruption. Symlink encoding has a one-block/inline capacity limit and can fail with `-ENAMETOOLONG`.

## Test/Build Signals
Build coverage requires UDF directory, symlink, exportfs, CRC, and VFS APIs. Runtime signals include warnings for missing `..`, wrong parent ICB, low link counts, failed rename refind, and malformed names. Useful behavioral tests include lookup of hidden/deleted entries under mount flags, AD-in-ICB directory expansion, mkdir/rmdir link counts, cross-directory rename of directories, symlink round trips, and NFS file-handle encode/decode.

