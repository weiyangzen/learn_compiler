# Research: sources/linux/fs/bad_inode.c

## Purpose
This file provides a standard VFS representation for inodes that could not be read or are otherwise unusable. Once marked bad, normal file and inode operations fail consistently with `-EIO`.

## Important APIs/Data Structures
Public APIs are `make_bad_inode`, `is_bad_inode`, and `iget_failed`. The file defines `bad_file_ops` and `bad_inode_ops`, whose operation callbacks mostly return `-EIO` or `ERR_PTR(-EIO)`.

## Control Flow
Filesystems call `make_bad_inode` after an inode read failure. The function removes the inode from the hash, assigns a regular-file mode and timestamps, installs bad inode/file operations, and disables xattr operation flags. `iget_failed` applies that transformation to a new locked inode, unlocks it, and drops the reference. `is_bad_inode` checks whether `i_op` points at the bad operations table.

## Dependencies
It depends on VFS inode and dentry operations, export symbols, ACL and fiemap types, and normal inode lifecycle functions such as `remove_inode_hash`, `unlock_new_inode`, and `iput`.

## Integration Points
Filesystem inode loaders use `iget_failed` on construction failure or `make_bad_inode` when an existing inode becomes unusable. VFS callers then receive deterministic I/O errors for lookup, create, permission, getattr, xattr, symlink, fiemap, ACL, and open operations.

## Risks
This file is intentionally blunt: once an inode is marked bad, there is no recovery path here. Filesystems must avoid calling it for transient conditions where retry would be correct. The `is_bad_inode` test relies on the operations table pointer, so any alternative bad-inode implementation would not be detected.

## Test/Build Signals
Build signals are exported symbols consumed by filesystem code. Runtime signals include failed inode reads leading to unlocked and dropped new inodes, open returning `-EIO`, and all VFS metadata operations on bad inodes failing without dereferencing filesystem-private state.
