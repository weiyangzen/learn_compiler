# Research: sources/linux/fs/ocfs2/refcounttree.h

## Purpose
`refcounttree.h` declares the public OCFS2 refcount tree interface used by reflink, CoW, xattr, truncate/delete, and range remap code. It exposes the in-memory refcount tree object and the operations that coordinate shared physical cluster accounting.

## Important APIs/Data Structures
- `struct ocfs2_refcount_tree`: cached in-memory representation of one refcount tree root. It stores the rbtree node, root block number, generation, reference counter, local rw semaphore, DLM lock resource, removal flag, metadata cache lock fields, I/O mutex, and superblock pointer.
- `ocfs2_purge_refcount_trees()`: removes cached tree objects during teardown.
- `ocfs2_lock_refcount_tree()` / `ocfs2_unlock_refcount_tree()`: public lock/unlock pair for a root block number, optionally returning the root buffer.
- `ocfs2_decrease_refcount()` and `ocfs2_increase_refcount()`: mutate physical cluster reference counts inside a locked tree.
- `ocfs2_prepare_refcount_change_for_del()`: estimates credits and metadata blocks before deleting shared clusters.
- `ocfs2_refcount_cow()` and `ocfs2_refcount_cow_xattr()`: make shared file or xattr clusters private before modification.
- `struct ocfs2_post_refcount`: optional callback and credit bundle for work that must run in the same transaction after refcount-related extent changes.
- `ocfs2_duplicate_clusters_by_page()` and `ocfs2_duplicate_clusters_by_jbd()`: two cluster-copy backends for file data and journaled metadata-like xattr data.
- Reflink APIs: `ocfs2_reflink_ioctl()`, `ocfs2_reflink_remap_blocks()`, `ocfs2_reflink_inodes_lock()`, `ocfs2_reflink_inodes_unlock()`, and `ocfs2_reflink_update_dest()`.

## Control Flow
Callers generally lock a refcount tree with `ocfs2_lock_refcount_tree()`, operate on refcount records and related extent trees, then call `ocfs2_unlock_refcount_tree()`. Modification callers must also supply journal handles, metadata allocators, and deallocation contexts where needed.

Deletion paths call `ocfs2_prepare_refcount_change_for_del()` before starting a transaction, then call `ocfs2_decrease_refcount()` inside the transaction. Write paths call `ocfs2_refcount_cow()` before modifying file clusters. Xattr paths use `ocfs2_refcounted_xattr_delete_need()` for sizing and `ocfs2_refcount_cow_xattr()` for copy-on-write. Reflink paths use the inode lock helpers, remap helper, and destination-size updater.

## Dependencies
The header assumes OCFS2 core types such as `struct ocfs2_super`, `struct ocfs2_lock_res`, `struct ocfs2_caching_info`, `struct ocfs2_alloc_context`, `struct ocfs2_cached_dealloc_ctxt`, `struct ocfs2_extent_tree`, `struct ocfs2_xattr_value_root`, and `struct ocfs2_xattr_value_buf` are visible to including files.

It also depends on Linux VFS types including `struct inode`, `struct buffer_head`, `handle_t`, `loff_t`, and user pointer annotations.

## Integration Points
- Included by OCFS2 file, xattr, truncate, reflink, and allocation paths that need shared-cluster semantics.
- Provides the transaction callback hook used when extent changes and higher-level metadata updates must be committed atomically.
- Exposes lock helpers so callers can coordinate refcount tree mutation with inode and cluster locks.

## Risks
- The header exposes low-level primitives with strict locking expectations but does not encode those expectations in types.
- Several APIs require callers to precompute credits and pass correctly locked trees, allocators, and deallocation contexts.
- `struct ocfs2_refcount_tree` internals are visible, so misuse by external OCFS2 code could bypass intended lifecycle management.

## Test/Build Signals
- Build failures here usually indicate signature drift between `refcounttree.c` and callers.
- Static analysis should check that lock/unlock pairs and returned buffer heads are balanced.
- Integration tests should cover all declared public paths: CoW, xattr CoW/delete sizing, refcount increment/decrement, tree removal, reflink ioctl, range remap, inode double locking, and destination size update.
