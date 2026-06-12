# Research: sources/linux/fs/btrfs/backref.c

## Purpose
This file implements Btrfs backreference discovery. It maps logical extents back to the leaves, roots, inodes, file offsets, and tree parents that reference them, supports fast shared-extent checks for fiemap-like callers, converts inode refs into paths, iterates tree block backrefs, and builds the relocation/generic backref cache used to reason about parent-child tree block relationships.

## Important APIs/Data Structures
- Public entry points include `btrfs_find_all_leafs`, `btrfs_find_all_roots`, `btrfs_is_data_extent_shared`, `iterate_extent_inodes`, `iterate_inodes_from_logical`, `paths_from_inode`, `btrfs_ref_to_path`, `extent_from_logical`, `tree_backref_for_extent`, `btrfs_find_one_extref`, `init_data_container`, `init_ipath`, `btrfs_backref_iter_alloc`, `btrfs_backref_iter_start`, `btrfs_backref_iter_next`, and the `btrfs_backref_*cache*` helpers.
- `struct extent_inode_elem` is the private linked-list record for inode number, file offset, data length, and next pointer attached to leaf references.
- `struct prelim_ref`, `struct preftree`, and `struct preftrees` hold direct refs, indirect refs with search keys, and indirect refs missing keys in mergeable red-black trees before they are resolved to parent bytenrs.
- `struct share_check` carries the state for early sharedness detection: target root, inode, data bytenr, generation, current share count, self-reference count, and whether delayed drop refs prevent early exits.
- `struct btrfs_backref_iter` is initialized over an extent item and advances through inline and keyed tree block backrefs.
- `struct btrfs_backref_cache`, `struct btrfs_backref_node`, and `struct btrfs_backref_edge` model a bidirectional graph of tree blocks and parents for relocation and generic backref cache users.
- `btrfs_prelim_ref_cache` is a slab cache for `struct prelim_ref` objects, created by `btrfs_prelim_ref_init` and destroyed by `btrfs_prelim_ref_exit`.

## Control Flow
The core walker is `find_parent_nodes`. It looks up the extent item for `ctx->bytenr`, optionally folds in delayed refs for a transaction/time sequence, parses inline refs with `add_inline_refs`, scans keyed refs with `add_keyed_refs`, supplies missing first keys with `add_missing_keys`, resolves indirect refs through filesystem tree searches, then adds resolved parent bytenrs and optional inode lists into `ctx->refs` and roots into `ctx->roots`.

Data-extent inode discovery starts with `btrfs_find_all_leafs`, then `iterate_extent_inodes` walks each referencing leaf, resolves roots with `btrfs_find_all_roots_safe`, and invokes the caller callback for every `(inum, offset, num_bytes, root)` tuple. `iterate_inodes_from_logical` first calls `extent_from_logical` to translate an arbitrary logical address into the containing data extent and extent-item position.

Sharedness checks call `btrfs_is_data_extent_shared`. It joins or observes a transaction, populates a `btrfs_backref_walk_ctx`, repeatedly walks from the data extent up through parent tree blocks, and stops as soon as direct refs, other roots/inodes, or cached path state prove the extent shared or not shared. It also maintains path-level and small previous-extent caches in `btrfs_backref_share_check_ctx`.

Path reporting flows through `paths_from_inode`, which scans regular inode refs and extended inode refs, calls `inode_to_path`, and uses `btrfs_ref_to_path` to walk parent directories backwards into a caller-provided `btrfs_data_container`.

The backref-cache path allocates nodes/edges, iterates tree backrefs for a block, handles direct shared block refs by parent bytenr, handles indirect tree refs by searching a root path for parents, then finalizes pending upper edges with `btrfs_backref_finish_upper_links`. Cleanup tears down pending edges, useless nodes, extent buffers, root refs, and rb-tree entries.

## Dependencies
This file depends on Btrfs extent-tree, fs-tree, delayed-ref, tree-mod-log, relocation, tree-checker, locking, ulist, accessors, and disk I/O helpers. It also uses Linux red-black trees, slab allocation, tracepoints, lockdep assertions, sequence tracking, `extent_buffer` accessors, and VFS/kernel allocation conventions such as `GFP_NOFS`.

## Integration Points
- Fiemap-style shared extent checks use `btrfs_alloc_backref_share_check_ctx`, update leaf position fields, and call `btrfs_is_data_extent_shared`.
- Logical inode/path reporting ioctls or diagnostics can use `iterate_inodes_from_logical`, `iterate_extent_inodes`, `paths_from_inode`, `init_data_container`, and `init_ipath`.
- Quota, relocation, scrub, and extent-tree users rely on root and parent discovery through `btrfs_find_all_roots`, `btrfs_find_all_leafs`, `tree_backref_for_extent`, and the backref iterator.
- Relocation code integrates with `btrfs_backref_cache` to build and maintain the graph of COWed, pending, detached, root, and reloc-root tree blocks.
- Callers may provide `btrfs_backref_walk_ctx` callbacks for extent-item filtering, data-ref skipping, leaf-root cache lookup/store, and early indirect data-ref iteration.

## Risks
- Delayed refs can be positive or negative and must be merged before deciding sharedness; early `BACKREF_FOUND_SHARED` is intentionally ignored in parts of delayed-ref processing until cancellation by drop refs is ruled out.
- Indirect data refs may have offsets derived from historical underflow behavior, so `resolve_indirect_ref` clamps impossible offsets to zero to avoid missing valid file extent items.
- Ownership of inode lists is moved between `prelim_ref`, temporary `ulist` nodes, and final `ctx->refs`; missed nulling or cleanup would risk leaks, double frees, or use-after-free.
- Consistency depends on the selected view: transaction plus tree-mod-log sequence, commit root under `commit_root_sem`, or the special `BTRFS_SEQ_LAST` path used by qgroups.
- The path cache is valid only for single-path walks and generation checks; multiple leaves or mixed direct/indirect parent paths force cache invalidation.
- Backref-cache construction assumes shareable roots, correct tree levels, and consistent parent pointers; corruption returns `-EUCLEAN`, panics on duplicate cache insertion, or moves nodes to cleanup lists.

## Test/Build Signals
- Build coverage must include the Btrfs objects that call `btrfs_prelim_ref_init/exit`, backref walking, relocation backref cache, and backref iterator functions.
- Runtime signals include successful logical-to-inode queries, path reconstruction for regular and extended inode refs, fiemap shared/unshared reporting, and root discovery across snapshots and reflinks.
- Transaction-sensitive tests should cover delayed add/drop refs, commit-root-only walking, tree-mod-log old-root walking, and deleted root handling.
- Corruption and validation paths are visible through `-EUCLEAN`, `-ENOENT`, `-ENOTSUPP`, debug messages, `WARN_ON`/`ASSERT`, and tracepoints such as preliminary ref insert/merge.
