# Research: sources/linux/fs/ocfs2/refcounttree.c

## Purpose
`refcounttree.c` implements OCFS2's shared-cluster refcount tree machinery. It supports reflinked files, copy-on-write, shared xattr values, reference count record insertion/removal/splitting/merging, refcount tree locking and caching, and remapping ranges between inodes.

The code maintains on-disk `ocfs2_refcount_block` structures and integrates them with inode extent trees so physical clusters can be shared safely until a write, truncate, xattr update, or remap requires ownership changes.

## Important APIs/Data Structures
- `struct ocfs2_refcount_tree`: in-memory cache and lock object for one on-disk refcount tree root. It is keyed by root block number, refcounted with `kref`, guarded by an rw semaphore, backed by an OCFS2 DLM lock resource, and registered as `ocfs2_caching_info`.
- `struct ocfs2_cow_context`: work context for CoW operations; holds the inode, CoW range, data extent tree, refcount tree/root buffer, metadata/data allocators, deallocation context, callbacks for cluster lookup and duplication, and optional post-refcount callback.
- `ocfs2_refcount_caching_ops`: metadata-cache operations for refcount blocks.
- Public APIs include `ocfs2_lock_refcount_tree()`, `ocfs2_unlock_refcount_tree()`, `ocfs2_purge_refcount_trees()`, `ocfs2_decrease_refcount()`, `ocfs2_prepare_refcount_change_for_del()`, `ocfs2_refcount_cow()`, `ocfs2_refcount_cow_xattr()`, `ocfs2_add_refcount_flag()`, `ocfs2_remove_refcount_tree()`, `ocfs2_try_remove_refcount_tree()`, `ocfs2_increase_refcount()`, `ocfs2_reflink_ioctl()`, `ocfs2_reflink_remap_blocks()`, `ocfs2_reflink_inodes_lock()`, `ocfs2_reflink_inodes_unlock()`, and `ocfs2_reflink_update_dest()`.
- Internal record operations include lookup, insert, split, merge, increase, decrease, leaf expansion, and leaf removal.

## Control Flow
Refcount tree objects are cached per superblock in `osb_rf_lock_tree`, with `osb_ref_tree_lru` as a fast path. `ocfs2_get_refcount_tree()` finds or allocates a tree object, reads the root block to learn its generation, initializes its lock resource, and inserts it into the superblock rbtree. `ocfs2_lock_refcount_tree()` then takes the DLM refcount lock, takes the local rw semaphore, reads the root block, and detects stale generations so freed/recreated roots get a fresh in-memory object.

Refcount tree creation and attachment happen through `ocfs2_create_refcount_tree()` and `ocfs2_set_refcount_tree()`. Creation reserves metadata, initializes a root `ocfs2_refcount_block`, sets `OCFS2_HAS_REFCOUNT_FL` and `i_refcount_loc` in the dinode, and installs the in-memory tree. Setting an existing tree increments the root `rf_count` and points another inode at the same root.

Refcount record modification starts with `ocfs2_get_refcount_rec()`, which handles inline root records or btree leaf records. Increase operations iterate through the requested physical cluster range, either increment an exact record, insert a new hole record with refcount one, or split an existing record. Decrease operations require existing records, decrement exact or split ranges, remove zero-count records, optionally record cluster deallocations, and remove empty leaf refcount blocks. Full leaf blocks are expanded by converting inline roots to a btree or adding/splitting leaf refcount blocks.

CoW starts in `ocfs2_refcount_cow()`. It walks file extents and calls `ocfs2_refcount_cow_hunk()` for refcounted ranges. The hunk calculator tries to align work to `MAX_CONTIG_BYTES` boundaries for better I/O. `ocfs2_replace_cow()` repeatedly maps clusters and `ocfs2_make_clusters_writable()` either clears the refcount flag if the physical clusters have refcount one, or allocates new clusters, duplicates data, replaces the inode extent, and decreases the old refcount. File data duplication uses page-cache based copying; xattr CoW uses journaled block copying.

Reflink creation goes through `ocfs2_reflink_ioctl()`, path creation checks, `ocfs2_reflink()`, and `__ocfs2_reflink()`. The source is flushed, attached to a refcount tree if needed, the new inode is locked, extents and xattrs are duplicated as shared refcounted extents, and destination inode attributes are completed. Range remapping is handled by `ocfs2_reflink_remap_blocks()`, which ensures both inodes use the same refcount tree, converts destination inline data if needed, punches destination ranges, marks source extents refcounted, inserts destination shared extents, and updates refcounts.

## Dependencies
This file depends on OCFS2 inode, allocation, suballocation, journaling, metadata cache, extent map/tree, xattr, directory/namei, file, symlink, DLM glue, quota, and buffer-head I/O support. It also uses Linux helpers for sorting, writeback, bio/block devices, security, path lookup, fsnotify, quota charging, and VFS inode locking.

On-disk correctness relies on `ocfs2_validate_refcount_block()` checking ECC, signatures, block number, and filesystem generation before refcount block use.

## Integration Points
- Reflink ioctl and VFS-like reflink helper path for full-file shared copies.
- Range remap helpers used by file operations that share physical clusters between inodes.
- Write path and xattr path CoW helpers that make shared clusters private before modification.
- Truncate/delete path helpers for preparing credits and decreasing refcounts.
- Inode feature management through `OCFS2_HAS_REFCOUNT_FL`, `OCFS2_INLINE_DATA_FL`, and refcounted extent flags.
- Quota integration through `dquot_alloc_space_nodirty()` when adding shared extents to a target inode.

## Risks
- The file mixes cluster locks, local rw semaphores, inode locks, allocation semaphores, journal transactions, and VFS locks. Ordering mistakes can deadlock or corrupt metadata.
- Refcount records are sorted by full 64-bit cpos but btree indexing uses low 32 bits, requiring careful split-position selection to avoid overlapping low-cpos ranges.
- Leaf expansion and record splitting must reserve enough metadata and journal credits before mutation; underestimation risks transaction failure mid-operation.
- Generation handling is essential because refcount root blocks can be freed and recreated at the same block number by another node.
- CoW data duplication differs between file data and xattr data. Page-cache, writeback mode, unwritten extents, and ordered data mode all affect when bytes must be copied or flushed.
- Range remap refuses to merge different refcount trees, which is a deliberate functional limitation.

## Test/Build Signals
- Compile-time signals include public prototypes in `refcounttree.h`, callbacks matching OCFS2 extent and metadata cache APIs, and kernel VFS API compatibility.
- Runtime validation signals include refcount block ECC/signature checks, generation mismatch handling, extensive `BUG_ON` invariants for record boundaries, tracepoints for record insert/split/change, CoW, reflink, and double locking.
- Functional scenarios should include creating a reflink, CoWing a shared file data range, CoWing xattr values, truncating shared extents, deleting the last refcount-tree user, remapping ranges, handling inline data, and racing refcount tree recreation across nodes.
