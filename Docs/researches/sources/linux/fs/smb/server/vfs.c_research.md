# Research: sources/linux/fs/smb/server/vfs.c

## Purpose
Adapts SMB file semantics to Linux VFS operations: path lookup beneath shares, create/mkdir, read/write, streams in xattrs, fsync, rename/link/remove/truncate, xattrs, sparse/allocated ranges, security descriptor xattrs, DOS attributes, directory metadata, copychunk, and POSIX ACL initialization/inheritance.

## Important APIs/Data Structures
Exports the broad `ksmbd_vfs_*` API surface declared in `vfs.h`. Key helper data includes `struct ksmbd_dir_info`, `struct ksmbd_readdir_data`, `struct ksmbd_kstat`, `struct xattr_ntacl`, and `struct xattr_dos_attrib`. It uses `struct ksmbd_file` from the cache layer for open state, desired access, streams, and inode state.

## Control Flow
Most operations resolve paths relative to `share_conf->vfs_path` with `LOOKUP_BENEATH` and optional caseless directory scans. File IO validates access masks, stream state, and byte-range locks before calling kernel read/write/copy APIs. Metadata paths encode/decode Samba-compatible NDR xattrs and verify NTACL hashes against current POSIX ACL state.

## Dependencies
Depends on Linux VFS, xattr, POSIX ACL, filelock, fallocate, splice/copy range, SHA-256, KSMBD oplock, auth, stats, ACL, NDR, share config, and connection/session structures.

## Integration Points
Called by SMB create, read, write, query info, set info, ioctl/copychunk, security-info, directory enumeration, and close/delete-on-close paths. It updates stats counters and breaks oplocks before modifying data.

## Risks
Path traversal prevention relies on `LOOKUP_BENEATH` and share-root handling. Xattr-backed streams and NTACLs have size and hash integrity risks. Lock checks, oplock breaks, and delete/rename interactions are concurrency-sensitive.

## Test/Build Signals
Important tests include symlink escape prevention, caseless lookup, create/remove/rename/link/truncate, alternate data streams, byte-range lock conflicts, copychunk overlap, DOS attribute persistence, NTACL hash invalidation, and POSIX ACL enabled/disabled builds.
