# Research: sources/linux/fs/erofs/namei.c

## Purpose
This file implements EROFS directory name lookup using sorted directory blocks and binary search within and across blocks.

## Important APIs/Data Structures
Public APIs include `erofs_namei` and `erofs_dir_iops`. Static helpers include `erofs_dirnamecmp`, `find_target_dirent`, and `erofs_find_target_block`. It uses `struct erofs_qstr`, `struct erofs_dirent`, `struct erofs_buf`, and NID/dtype outputs.

## Control Flow
`erofs_namei` builds an internal query string and calls `erofs_find_target_block`. That helper binary-searches directory blocks by comparing the query with the first name in candidate blocks, keeping matched-prefix hints to reduce comparison work, and retains the best block candidate. If the candidate block has multiple entries, `find_target_dirent` binary-searches within the block using name offsets to bound names. `erofs_lookup` rejects names longer than `EROFS_NAME_LEN`, calls `erofs_namei`, maps `-ENOENT` to a negative dentry, otherwise loads the target inode with `erofs_iget`, and returns `d_splice_alias`.

## Dependencies
The file depends on EROFS metadata buffers, sorted on-disk directory entries, xattr/ACL/fiemap inode operation helpers, tracing, and VFS dentry lookup APIs.

## Integration Points
`erofs_dir_iops` is installed on directory inodes by `inode.c`; it combines lookup with getattr, listxattr, ACL, and fiemap operations. Directory iteration in `dir.c` uses compatible parsing but linear iteration.

## Risks
Binary search assumes directory names are sorted. Corrupt name offsets, zero dirent counts, or non-NUL-bounded names can produce `-EFSCORRUPTED` or skipped entries. Prefix tracking must not read beyond the query's terminating NUL.

## Test/Build Signals
Tests should cover lookups in one-entry and multi-entry blocks, multi-block directories, missing names before and after existing names, maximum-length names, corrupted name offsets, and negative dentry behavior.
