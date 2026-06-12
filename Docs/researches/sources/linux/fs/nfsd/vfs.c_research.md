# Research: sources/linux/fs/nfsd/vfs.c

## Purpose
`vfs.c` is the NFS server's main adapter between protocol operations and Linux VFS operations. It maps local errors to NFS status values, performs export-aware lookup and mount traversal, checks nfsd-specific permissions, implements file and directory mutation helpers, handles read/write/commit I/O, and provides NFSv4 extended attribute, clone, copy, and fallocate support.

## Important APIs/Data Structures
- Exported status and lookup helpers include `nfserrno`, `nfsd_cross_mnt`, `nfsd_lookup_dentry`, `nfsd_lookup`, and `nfsd_mountpoint`.
- Attribute and metadata helpers include `nfsd_setattr`, `nfsd_create_setattr`, `commit_metadata`, and the local `nfsd_sanitize_attrs`.
- I/O APIs include `nfsd_open`, `nfsd_open_verified`, `nfsd_splice_read`, `nfsd_iter_read`, `nfsd_read_splice_ok`, `nfsd_read`, `nfsd_vfs_write`, `nfsd_write`, and `nfsd_commit`.
- Namespace and object mutation APIs include `nfsd_create_locked`, `nfsd_create`, `nfsd_readlink`, `nfsd_symlink`, `nfsd_link`, `nfsd_rename`, `nfsd_unlink`, `nfsd_readdir`, `nfsd_statfs`, and `nfsd_permission`.
- NFSv4-gated APIs include `nfsd4_is_junction`, `nfsd4_clone_file_range`, `nfsd_copy_file_range`, `nfsd4_vfs_fallocate`, `nfsd_getxattr`, `nfsd_listxattr`, `nfsd_removexattr`, and `nfsd_setxattr`.
- Internal structs include `accessmap`, `nfsd_write_dio_seg`, `buffered_dirent`, and `readdir_data`.

## Control Flow
Most entry points begin by verifying a file handle with `fh_verify`, obtaining write access with `fh_want_write` when needed, and translating VFS errors through `nfserrno`. Lookup walks one component without following symlinks, special-cases dot entries, and uses `nfsd_cross_mnt` plus export lookup to decide whether mount traversal is legal.

Attribute changes sanitize NFS semantics into Linux `iattr` rules, optionally check guard time, split size changes from other metadata, retry on delegations, update security labels and POSIX ACLs, fill weak-cache-consistency attributes, and commit metadata for synchronous exports. Creation, link, rename, unlink, and symlink paths follow the same pattern: validate names and file handles, lock or start the VFS operation, fill pre/post attributes, call the VFS helper, commit metadata, and return NFS status.

Read operations acquire an `nfsd_file`, then choose splice or iterator-based reads. Iterator reads can use direct I/O or `IOCB_DONTCACHE` depending on `nfsd_io_cache_read` and file alignment. Writes convert the RPC `xdr_buf` payload into bio vectors, optionally split direct-I/O-aligned and buffered segments, perform `vfs_iocb_iter_write`, update stats and fsnotify, check writeback errors, and manage NFS write verifiers. Readdir buffers one page of directory entries to avoid calling back into filesystem lookup from filldir callbacks.

## Dependencies
This file depends on the VFS, dcache, mount, exportfs, splice, xattr, security, writeback, fsnotify, lock/delegation, and XDR infrastructure. Local nfsd dependencies include `xdr3.h`, `xdr4.h` under `CONFIG_NFSD_V4`, `nfsd.h`, `vfs.h`, `filecache.h`, and `trace.h`. It uses file-handle helpers, export flags, nfsd net namespace state, write verifiers, nfsd stats, and NFS protocol status constants.

## Integration Points
- NFSv2/v3/v4 procedure implementations call these helpers after decoding request arguments and before encoding replies.
- The file cache integrates through `nfsd_file_acquire_gc`, `nfsd_file_put`, `nfsd_file_close_inode_sync`, and `nfsd_file_is_cached`.
- Export handling integrates through `rqst_exp_get_by_name`, `rqst_exp_parent`, `check_nfsd_access`, `EX_ISSYNC`, `EX_NOHIDE`, `NFSEXP_CROSSMOUNT`, and `NFSEXP_V4ROOT`.
- Tracing is integrated throughout with `trace_nfsd_*` calls defined in `trace.h`.
- NFSv4 state and compound handling integrate with clone/copy, xattrs, junction detection, delegation retry, and callback-visible verifier resets.

## Risks
- Permission rules are protocol-sensitive; owner override, local special-file access, read-only exports, immutable/append-only inodes, and GSS-related flags can easily regress client compatibility.
- Mount traversal is subtle because export references pin mounts while dentries may belong to different namespace views.
- Write verifier reset logic is critical: resetting on transient errors can cause needless client recovery, while failing to reset after durable-storage uncertainty can violate protocol guarantees.
- Direct I/O alignment and mixed buffered/direct write segmentation are easy to get wrong and can produce short I/O, alignment failures, or cache incoherency.
- Directory buffering exists to avoid filesystem deadlocks; bypassing that pattern in filldir-related changes is risky.
- Several paths rely on pre/post attribute filling for weak cache consistency, so early returns can affect client cache behavior.

## Test/Build Signals
- Build signals include compiling nfsd with and without `CONFIG_NFSD_V4`, plus xattr, POSIX ACL, security-label, and pNFS-related configurations.
- Runtime coverage should exercise NFS lookup across exports and mountpoints, setattr with guard time and ACLs, create/link/rename/unlink, symlink/readlink, statfs, readdir cookies, reads via splice and iterator, buffered/direct/don't-cache writes, unstable writes plus COMMIT, and NFSv4 xattr/clone/fallocate operations.
- Tracepoints such as `nfsd_read_*`, `nfsd_write_*`, `nfsd_vfs_*`, and write-verifier reset events provide useful validation signals.
