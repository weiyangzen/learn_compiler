# Research: sources/linux/fs/attr.c

## Purpose
This file implements generic VFS attribute-change permission checks and metadata-copy helpers. It validates chmod/chown/truncate/timestamp changes, handles idmapped mounts, drops privilege bits when required, checks size limits, and dispatches validated changes to filesystem `setattr` methods.

## Important APIs/Data Structures
- `setattr_should_drop_sgid()` and `setattr_should_drop_suidgid()` decide whether setgid/setuid bits must be removed.
- `setattr_prepare()` performs common permission and privilege-removal checks for filesystem `->setattr` implementations.
- `inode_newsize_ok()` validates truncate/extend sizes against rlimits, superblock limits, verity, and swapfile use.
- `setattr_copy()` copies uid/gid/mode/time fields into a generic inode, with `setattr_copy_mgtime()` for multigrain timestamps.
- `may_setattr()` checks immutable/append-only and timestamp-touch permissions.
- `notify_change()` is the central VFS entry point for applying attribute changes to a dentry.

## Control Flow
Permission helpers first map inode ownership through the mount idmap. `chown_ok()` and `chgrp_ok()` allow changes for current owners in limited cases or callers with appropriate capabilities over the inode's uid/gid; invalid mapped ids can fall back to superblock user namespace capability checks.

`setattr_prepare()` validates requested size changes before forced-attribute handling, denies unauthorized uid/gid/mode/time changes, clears setgid from requested modes when the caller lacks group/capability rights, and invokes `security_inode_killpriv()` when privilege xattrs need removal. `inode_newsize_ok()` rejects negative sizes, over-rlimit extensions, over-superblock-limit extensions, and truncation of active swapfiles.

`notify_change()` requires the inode lock, calls `may_setattr()`, rejects chmod on symlinks, prepares current/truncated timestamps, decides whether `ATTR_KILL_PRIV` is needed, folds `ATTR_KILL_SUID`/`ATTR_KILL_SGID` into mode changes, validates uid/gid mappings, calls `security_inode_setattr()`, breaks delegations unless `ATTR_DELEG` is present, calls the filesystem-specific `->setattr` or `simple_setattr()`, then emits fsnotify and LSM post-setattr notifications on success.

## Dependencies
The file depends on VFS inode/dentry/idmap helpers, capability checks, Linux security module hooks, fsnotify, file delegation breaking, resource limits and signals, timestamp truncation/current-time helpers, immutable/append/swapfile/verity inode flags, and simple filesystem setattr helpers.

## Integration Points
Filesystem `->setattr` implementations normally call `setattr_prepare()` and `setattr_copy()`. Syscalls such as chmod, chown, truncate, utimensat, and file-write privilege stripping route through `notify_change()`. Network filesystems use `delegated_inode` handling to coordinate write delegations.

## Risks
Idmapped mount handling is subtle; using raw uid/gid checks would cause permission or overflow bugs. `notify_change()` mutates `attr->ia_valid` and `ia_mode` while folding kill flags, so callers must not reuse stale assumptions after the call. The function intentionally BUGs if `ATTR_MODE` is combined with kill-suid/sgid flags before folding. Timestamp behavior differs for multigrain timestamp inodes. Delegation break handling requires callers to drop locks and retry when `-EWOULDBLOCK` is returned.

## Test/Build Signals
Build coverage is broad because VFS and filesystems depend on these exports. Runtime tests should cover idmapped chmod/chown, invalid uid/gid mappings, setuid/setgid stripping, immutable/append-only denial, symlink chmod rejection, truncate over `RLIMIT_FSIZE` and superblock max bytes, swapfile truncation denial, verity truncation denial, delegation retry, and multigrain timestamp updates.
