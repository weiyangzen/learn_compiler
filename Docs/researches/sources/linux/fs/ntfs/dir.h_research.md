# Research: sources/linux/fs/ntfs/dir.h

## Purpose

`dir.h` declares the small public directory interface used by the NTFS driver. It exposes the `$I30` directory index name, the alias-return structure used during lookup, and the core directory lookup/emptiness helpers implemented in `dir.c`.

## Important APIs/data structures

- `struct ntfs_name` packages a resolved MFT reference, NTFS filename namespace type, UTF-16 name length, and optional flexible-array filename. It is packed because it mirrors compact on-disk-derived metadata returned to lookup code.
- `extern __le16 I30[5]` provides the little-endian `$I30` index name shared by directory, inode, EA, file, and index paths.
- `ntfs_lookup_inode_by_name()` returns an MFT reference for a UTF-16 filename in a directory and may return a heap-allocated `struct ntfs_name`.
- `ntfs_check_empty_dir()` checks whether a mapped directory MFT record contains only an empty resident index root.

## Control flow

The header has no executable control flow. It provides declarations that let callers pass NTFS internal inode and MFT-record objects to `dir.c` without knowing the implementation details of index walking or directory record validation.

## Dependencies

The header includes `inode.h` so `struct ntfs_inode` is visible. Its function signatures also depend on NTFS layout types such as `struct mft_record`, little-endian UTF-16 names, and kernel integer typedefs.

## Integration points

Name lookup code uses `ntfs_lookup_inode_by_name()` and the optional `struct ntfs_name` result to avoid dcache aliasing when users address a file through a DOS short name or case-insensitive alias. Directory deletion/unlink paths can call `ntfs_check_empty_dir()` before removing a directory. The `I30` symbol is reused by index opening, parent directory sync, and directory index mutation routines.

## Risks

Callers own the allocated `struct ntfs_name` returned through `res` and must free it on all non-consumed paths. The lookup return value is an encoded MFT reference and errors must be checked through the driver's MFT-reference macros rather than by treating the raw `u64` as signed. The header comment names `i_mutex`, while current kernel code generally uses inode locks; mismatched locking expectations at call sites would be a correctness risk.

## Test/build signals

Build coverage should confirm all users see the same `I30` declaration and that flexible-array allocation of `struct ntfs_name` matches `dir.c`. Runtime signals come from lookup tests for exact names, case-folded aliases, DOS namespace names, and empty-directory checks before rmdir.
