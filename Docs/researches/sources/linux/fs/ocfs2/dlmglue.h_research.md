# Research: sources/linux/fs/ocfs2/dlmglue.h

## Purpose

`dlmglue.h` declares OCFS2's cluster lock interface and the lock value block formats exchanged through DLM lock resources. It is the public synchronization contract used by OCFS2 file, inode, export, dentry, quota, refcount, trim, orphan-scan, and mount/unmount paths.

## Important APIs/Data Structures

- `struct ocfs2_meta_lvb`, `struct ocfs2_qinfo_lvb`, `struct ocfs2_orphan_scan_lvb`, and `struct ocfs2_trim_fs_lvb` define big-endian wire/storage layouts for metadata communicated through DLM LVBs.
- `struct ocfs2_trim_fs_info` is the host-endian representation returned to trim callers.
- `struct ocfs2_lock_holder` supports recursive-lock tracking within a task.
- Metadata lock flags include `OCFS2_META_LOCK_RECOVERY`, `OCFS2_META_LOCK_NOQUEUE`, `OCFS2_LOCK_NONBLOCK`, and `OCFS2_META_LOCK_GETBH`.
- Lock subclasses (`OI_LS_NORMAL`, `OI_LS_PARENT`, `OI_LS_RENAME1`, `OI_LS_RENAME2`, `OI_LS_REFLINK_TARGET`) support lockdep ordering.
- The header declares wrappers for inode, rw, open, super, orphan scan, rename, NFS sync, trim, dentry, file/flock, quota info, and refcount locks.

## Control Flow

Callers initialize resources with functions such as `ocfs2_inode_lock_res_init`, `ocfs2_dentry_lock_res_init`, `ocfs2_file_lock_res_init`, `ocfs2_qinfo_lock_res_init`, and `ocfs2_refcount_lock_res_init`. Mount setup calls `ocfs2_dlm_init`, and teardown calls `ocfs2_dlm_shutdown`.

Most users acquire a lock with a type-specific wrapper, perform the protected operation, then call the matching unlock. Inode metadata callers commonly use the `ocfs2_inode_lock` macro, which maps to `ocfs2_inode_lock_full_nested` with normal subclass and no special flags. More specialized callers can request no-queue attempts, recovery behavior, nonblocking page-lock-safe behavior, or a buffer head refresh-only path.

## Dependencies

The header includes `dcache.h` because dentry lock initialization uses dentry-lock structures. It depends on core OCFS2 types such as `ocfs2_super`, `ocfs2_lock_res`, `ocfs2_dentry_lock`, `ocfs2_file_private`, `ocfs2_mem_dqinfo`, and `ocfs2_refcount_tree`, most of which are defined elsewhere.

## Integration Points

- `file.c` relies on the inode, rw, file, and NFS sync wrappers.
- `export.c` uses the NFS sync and inode locking declarations.
- `quota` paths use `ocfs2_qinfo_lock` and `ocfs2_qinfo_unlock`.
- Refcount/reflink paths use `ocfs2_refcount_lock` and lock resource initialization.
- Mount code must call `ocfs2_set_locking_protocol` before cluster protocol negotiation.

## Risks

The LVB structures are versioned and endian-sensitive; changing their fields without protocol and version review can break mixed-node clusters. Incorrect use of `OCFS2_META_LOCK_GETBH` can bypass a real lock acquisition and must only be used when a caller is already protected. Noqueue/nonblocking flags change failure modes to `-EAGAIN`, so callers must retry safely. Lock subclass misuse can hide or introduce ordering problems.

## Test/Build Signals

Build coverage should compile all declared wrappers and macro variants. Runtime validation should include cross-node metadata refresh, NFS export operations, trim status propagation, orphan-scan sequence propagation, quota info refresh, and recursive-lock tracker paths that return the expected `0`, `1`, or error values.
