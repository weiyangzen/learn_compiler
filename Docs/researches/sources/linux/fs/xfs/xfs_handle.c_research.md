# Research: sources/linux/fs/xfs/xfs_handle.c

## Purpose
This file implements XFS handle-based ioctls and parent-pointer retrieval. It converts paths or fds to persistent XFS handles, opens or reads symlinks by handle, lists and mutates extended attributes by handle, and returns parent-pointer records for files.

## Important APIs and Data Structures
- `xfs_find_handle`, `xfs_open_by_handle`, `xfs_readlink_by_handle`, `xfs_attrlist_by_handle`, `xfs_attrmulti_by_handle`, `xfs_ioc_getparents`, and `xfs_ioc_getparents_by_handle` are user-facing helpers.
- `struct xfs_handle` stores fixed fsid plus file id fields.
- `xfs_handle_to_dentry` decodes a userspace handle through exportfs.
- `struct xfs_getparents_ctx` wraps attr-list context, request state, target inode, output buffer, last record, and count.

## Control Flow
Handle generation resolves either an fd or path, checks that the inode is XFS and regular/directory/symlink, then writes an fs-only or full file handle to userspace. Handle decoding requires a directory parent file, validates handle length, and uses exportfs or direct `xfs_nfs_get_inode` lookup. Open-by-handle requires `CAP_SYS_ADMIN`, restricts targets to regular files and directories, enforces append/immutable/directory write rules, opens the dentry on the parent mount, and suppresses atime/cmtime on regular files.

Attribute listing by handle decodes the dentry, builds an XFS attr-list context, filters namespaces, formats packed `xfs_attrlist` entries, and copies the cursor and buffer back. Multi-attr copies an operation array, executes get/set/remove one-by-one, stores per-operation errors, and returns the array. Parent retrieval lists `XFS_ATTR_PARENT` attributes, decodes each parent pointer, formats records with parent filehandles and names, updates cursor/oflags, handles root and done flags, and supports both current-file and handle-selected targets.

## Dependencies
The file depends on user path/fd APIs, exportfs handle decoding, XFS inode and NFS lookup, xattrs, ACL invalidation, parent-pointer parsing, attr-list cursors, mount write access, capability checks, health marking, and copy_to/from_user.

## Integration Points
The ioctl layer calls these functions for legacy XFS handle and attrmulti interfaces and newer parent-pointer queries. `xfs_export.c` provides inode resolution semantics. `xfs_parent` encodes and decodes parent attributes. Health tracking is updated when corrupt parent attributes are detected.

## Risks
All handle operations are privileged, but decoded handles bypass pathname permission checks, so type restrictions and mount anchoring are important. User buffer sizes, operation counts, attr names, and cursors require careful validation. Parent-pointer listing must distinguish "buffer full after some records" from "buffer too small for one record". Mutable parent attributes can indicate corruption and mark inode health sick.

## Test and Build Signals
Tests should cover path/fd/fs handle generation, stale handle open, symlink read by handle, attr list cursor continuation, attrmulti per-op error reporting, parent pointer listing, root/done flags, too-small buffers, and lack of parent feature. The visible source has duplicated `fmode = OPEN_FMODE` and duplicated overflow-check comment; these are minor source hygiene signals, while compile tests should validate no structural duplication breaks parsing.
