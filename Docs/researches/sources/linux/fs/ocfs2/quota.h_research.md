# Research: sources/linux/fs/ocfs2/quota.h

## Purpose
`quota.h` defines OCFS2 in-memory quota structures and quota operation prototypes. It connects OCFS2’s local/global quota file design to the Linux VFS quota framework, including dquot state, quota chunk tracking, quota recovery, global quota locking, physical quota block validation, and local/global quota read/write/sync operations.

## Important APIs/Data Structures
- `OCFS2_MAXQUOTAS` is `2`, matching user and group quotas.
- `struct ocfs2_dquot` wraps `struct dquot` and adds local quota file offset, physical block, chunk pointer, cluster-wide use count, last globally synced space/inode usage, and deferred-drop list node.
- `struct ocfs2_recovery_chunk` and `struct ocfs2_quota_recovery` describe quota chunks and bitmaps that need recovery per quota type.
- `struct ocfs2_mem_dqinfo` stores in-memory quota-file metadata: type, flags, chunk/block counts, chunk list, global quota inode and lock resource, buffer heads for global/local headers, qtree info, delayed sync work, and optional recovery info.
- `OCFS2_DQUOT()` converts a generic VFS `struct dquot *` to `struct ocfs2_dquot *`.
- `struct ocfs2_quota_chunk` tracks loaded local quota chunks and header buffers.
- Externs expose kmem caches, qtree operations, VFS dquot operations, and the OCFS2 quota format.
- Function prototypes cover quota recovery, quota file I/O, global info read/write, dquot syncing/release, global quota locking, quota block validation, physical block reads, local dquot creation/release/write, and deferred dquot reference drops.

## Control Flow
This header has only inline wrappers. `ocfs2_sync_dquot()` calls `__ocfs2_sync_dquot(dquot, 0)` for normal sync, while `ocfs2_global_release_dquot()` calls `__ocfs2_sync_dquot(dquot, 1)` for release/freeing semantics. Other flow is implemented by quota C files using the declared structures and operations.

## Dependencies
It includes Linux types, slab, quota, list, and qtree quota headers. It also includes `ocfs2.h` for `struct ocfs2_super`, lock resources, and filesystem state used by quota metadata.

## Integration Points
- VFS quota integration uses `ocfs2_quota_operations` and `ocfs2_quota_format`.
- Global quota files use `ocfs2_global_ops` and global quota locking through `ocfs2_lock_global_qf()`.
- Local quota files and recovery integrate with OCFS2 node slots and recovery code through `ocfs2_begin_quota_recovery()` and `ocfs2_finish_quota_recovery()`.
- Deferred reference dropping integrates with OCFS2 workqueue state through `ocfs2_drop_dquot_refs()`.
- Disk quota structures are defined in `ocfs2_fs.h`; this header defines the in-memory layer over them.

## Risks
- Quota state spans local per-node files and global shared files; incorrect sync or recovery can leak or double-charge space/inode usage.
- `ocfs2_mem_dqinfo` buffer-head ownership and global quota lock nesting must be precise to avoid stale quota headers or deadlocks.
- Deferred dquot dropping via `llist_node` and work items requires lifetime discipline for cached dquots.
- Quota recovery bitmaps must align with local quota chunk layout or recovery will miss dirty entries.

## Test/Build Signals
- Build signals include VFS quota callbacks compiling against these prototypes and structure definitions.
- Runtime signals include enabling/disabling user and group quotas, quota reads/writes, dquot allocation/release, global sync, local quota file recovery after node failure, quota block validation, and correct enforcement of inode/space limits across clustered nodes.
