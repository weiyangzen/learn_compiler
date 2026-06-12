# Research: sources/linux/fs/smb/client/inode.c

## Purpose
This file implements the CIFS/SMB client's inode-facing VFS behavior: translating SMB metadata into Linux inodes, selecting inode/file operations, acquiring and revalidating attributes, invalidating page cache when server state changes, and handling core namespace mutations such as unlink, mkdir, rmdir, rename, truncate, setattr, getattr, and fiemap. It is the central bridge between SMB protocol replies and Linux inode semantics.

## Important APIs and Data Structures
- `struct cifs_fattr` is the main intermediate metadata object. Helpers such as `cifs_open_info_to_fattr()`, `smb311_posix_info_to_fattr()`, `cifs_unix_basic_to_fattr()`, and `reparse_info_to_fattr()` populate it from protocol-specific structures.
- `struct cifsInodeInfo` extends the VFS inode with SMB state: server unique id, create time, DOS attributes, reparse tag, oplock/cache flags, deferred close lists, symlink target, and invalidation bits.
- `cifs_fattr_to_inode()` writes a `cifs_fattr` into an inode, updates netfs remote size, timestamps, ownership, mode, nlink, symlink target, automount flag, cache coherency, and operation tables.
- `cifs_iget()` wraps `iget5_locked()` with CIFS-specific inode identity using unique id, create time, and type checks; it also handles directory inode collisions by disabling server inode numbers when needed.
- Public VFS entry points include `cifs_root_iget()`, `cifs_get_inode_info()`, `smb311_posix_get_inode_info()`, `cifs_unlink()`, `cifs_mkdir()`, `cifs_rmdir()`, `cifs_rename2()`, `cifs_getattr()`, `cifs_fiemap()`, `cifs_file_set_size()`, and `cifs_setattr()`.

## Control Flow
Inode creation and refresh usually starts with a path or open metadata query. `cifs_get_fattr()` chooses `server->ops->query_path_info()` unless metadata was already supplied, handles `-EREMOTE` as a DFS/junction placeholder, converts normal, POSIX, or reparse metadata to `cifs_fattr`, fills or synthesizes inode numbers, applies mount-option adjustments such as SFU emulation, ACL-derived modes, readonly mode clearing, and Minshall+French symlink detection, then returns the final fattr to `update_inode_info()`.

`cifs_fattr_to_inode()` is the final convergence point. It rejects type changes as stale, invalidates cache when mtime or size changed without a read oplock, updates timestamps and ownership, preserves dynamic permissions when requested, copies CIFS attributes and delete-pending state, updates remote and local size when safe, stores symlink targets, marks junctions as automounts, and initializes netfs and inode operation tables for new inodes.

Mutation paths build full SMB paths from dentries, acquire a tlink/tcon, perform server operation dispatch through `server->ops`, and then invalidate local cached state. `__cifs_unlink()` drops the dentry before network deletion to block concurrent opens, waits for outstanding I/O, closes deferred handles, tries POSIX delete or normal unlink, falls back to silly rename/delete-on-close for busy files, and may clear readonly DOS attributes before retrying. `cifs_rename2()` closes deferred handles on both source and target, tries server rename, retries after closing all deferred files for access failures, optionally unlinks/rmdirs the target for replace semantics, and marks parent directories stale.

Attribute revalidation flows through `cifs_dentry_needs_reval()`, `cifs_revalidate_file_attr()`, and `cifs_revalidate_dentry_attr()`. The checks consider delete-pending/tmpfile flags, local cache timestamp, read oplocks, lookup cache policy, cached directory leases, acreg/acdir timeouts, and hardlink behavior without server inode numbers. Mapping invalidation is serialized by `CIFS_INO_LOCK` in `cifs_revalidate_mapping()`.

## Dependencies
This file depends on VFS inode, dentry, path, setattr, fiemap, page-cache, and netfs APIs. SMB-specific behavior is abstracted through `struct TCP_Server_Info::ops`, with calls such as `query_path_info`, `query_file_info`, `get_srv_inum`, `unlink`, `mkdir`, `rmdir`, `rename`, `set_file_info`, `set_file_size`, `set_path_size`, `fiemap`, `query_reparse_point`, and `query_symlink`. It also uses CIFS support modules for path building, Unicode conversion, fscache, cached directories, DFS/reparse parsing, ACL mapping, and Minshall+French symlink checks.

## Integration Points
The file provides inode operations consumed by the CIFS filesystem registration and VFS paths. `cifs_set_ops()` selects operation tables from other SMB client files, including file ops, direct/strict/nobrl variants, directory ops, symlink ops, and namespace automount ops. Reparse and DFS junction handling integrates with `namespace.c` by setting `S_AUTOMOUNT`. Directory enumeration in `readdir.c` primes dentries through `cifs_iget()` and `cifs_fattr_to_inode()`. Symlink handling integrates with `link.c`, while time conversion and XID accounting come from `netmisc.c` and `misc.c`.

## Risks
- Attribute and cache coherency are subtle: changing size while local writers exist, stale oplock assumptions, or missed `CIFS_INO_INVALID_MAPPING` transitions can expose stale file data.
- Inode identity depends on server inode numbers and create time. Broken or colliding server inode numbers can alias dentries; the code mitigates this by disabling server inode numbers, but that changes hardlink recognition.
- Reparse point handling crosses many formats. Unsupported tags are intentionally allowed to fall through to the server in some cases, so regressions can appear only with specific Windows, WSL, NFS, DFS, or symlink configurations.
- Mutation paths manipulate dentries before and after network operations. Error paths that forget to rehash, revalidate, or restore DOS attributes can leave local namespace state inconsistent.
- The legacy SMB1 and Unix-extension branches are gated by config and server capability; they are less likely to be exercised by normal SMB3 testing.

## Test and Build Signals
- Build coverage requires CIFS/SMB client compilation with combinations of `CONFIG_CIFS_ALLOW_INSECURE_LEGACY`, `CONFIG_CIFS_XATTR`, `CONFIG_CIFS_FSCACHE`, and SMB3 POSIX support.
- Runtime signals should cover `stat`, `ls -l`, `mkdir`, `rmdir`, `rename`, `unlink`, `truncate`, `chmod`, `chown`, `touch`, `fiemap`, hardlinks, symlinks, DFS junctions, delete-pending files, readonly DOS attributes, and open-file replace/delete cases.
- Cache behavior should be tested with oplocks/leases enabled and disabled, `cache=strict`, direct I/O, forced `statx` sync, `noserverino`, DFS failover, and multiuser mounts.
