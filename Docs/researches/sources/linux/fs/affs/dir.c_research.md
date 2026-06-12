# Research: sources/linux/fs/affs/dir.c

## Purpose
Provides AFFS directory file and inode operations, including open/release state, cookie-based llseek, and readdir over AFFS hash chains.

## Important APIs/data structures
- `struct affs_dir_data` stores the last inode and i_version cookie for readdir continuation.
- `affs_dir_operations` wires open, read, llseek, iterate, fsync, release, and lease handling.
- `affs_dir_inode_operations` exposes create, lookup, link, unlink, symlink, mkdir, rmdir, rename, and setattr.
- `affs_readdir()` is the directory enumeration implementation.

## Control flow
Open allocates per-file continuation data. Readdir emits dot entries, decodes `ctx->pos` into hash bucket and chain index, locks the directory, reads the directory header, optionally resumes from cached inode when the i_version cookie still matches, walks hash buckets and chain links, emits each BSTR name, and records continuation state before unlocking. `ctx->pos` encodes hash position in high bits and chain position in low 16 bits.

## Dependencies
Depends on `affs_bread/brelse`, `AFFS_HEAD/Tail`, directory lock helpers, inode i_version helpers, VFS `dir_emit` and `generic_llseek_cookie`, and name/create operations from `namei.c`.

## Integration points
Assigned to directory inodes by `affs_iget()` and `affs_mkdir()`. Directory fsync uses `affs_file_fsync()`, linking directory reads with metadata sync from `file.c`.

## Risks
Very long hash chains are capped by the 16-bit chain position encoding and emit a warning past 65535 entries. Corrupt hash chains can produce read errors or loops only bounded by on-disk termination. Readdir continuation depends on directory i_version being updated by mutating operations.

## Test/build signals
Tests should enumerate empty, small, and collision-heavy directories; seek within directories; mutate between readdir calls; and verify lockdep-clean operation under parallel lookup/readdir.
