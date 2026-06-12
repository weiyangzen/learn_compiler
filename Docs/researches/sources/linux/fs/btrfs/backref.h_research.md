# Research: sources/linux/fs/btrfs/backref.h

## Purpose
This header defines the public contracts for Btrfs backreference walking, logical-to-inode/path reporting, data-extent sharedness checks, tree block backref iteration, and the backref cache graph used by relocation or generic tree-block parent discovery.

## Important APIs/Data Structures
- `BTRFS_ITERATE_EXTENT_INODES_STOP` is the non-error sentinel an inode-iteration callback can return to stop traversal.
- `iterate_extent_inodes_t` is the callback signature for resolved data extent references: inode number, file offset, byte length, root objectid, and caller context.
- `struct btrfs_backref_walk_ctx` is the main input/output object for backref walking. It carries the target `bytenr`, data-extent position filtering, transaction or filesystem view, result ulists, root ulists, and optional cache/filter/iteration callbacks.
- `struct inode_fs_paths` groups a `btrfs_path`, filesystem root, and `btrfs_data_container` used by inode-to-path reporting.
- `struct btrfs_backref_share_check_ctx` stores per-caller sharedness caches: the current and previous leaf bytenr, one path-cache entry per B-tree level, and a small previous-data-extent cache.
- `struct prelim_ref` is exposed for implementation sharing and records a normalized preliminary ref with root id, search key, level, count, inode list, parent bytenr, and target disk byte.
- `struct btrfs_backref_iter` exposes the current extent item/key and inline/keyed pointer offsets while iterating tree block backrefs.
- `struct btrfs_backref_node`, `struct btrfs_backref_edge`, and `struct btrfs_backref_cache` describe a bidirectional tree-block graph with rb-tree lookup, pending lists, COW state, root association, edge counts, and relocation-specific state.
- Function declarations cover context allocation/free, extent lookup, inline tree-backref extraction, inode/path iteration, root/leaf discovery, backref iterator movement, cache node/edge lifecycle, cache linkage, and error cleanup.

## Control Flow
Callers configure `btrfs_backref_walk_ctx` with a filesystem, logical bytenr, optional data offset, and optional transaction context. Leaf discovery populates `ctx->refs`, root discovery populates `ctx->roots`, and inode iteration calls an `iterate_extent_inodes_t` callback until completion or `BTRFS_ITERATE_EXTENT_INODES_STOP`.

For sharedness, callers allocate `btrfs_backref_share_check_ctx`, set the current leaf bytenr around repeated checks, call `btrfs_is_data_extent_shared`, and reuse the context to benefit from path and previous-extent caches. The implementation updates previous leaf state on return.

For tree block iteration, callers allocate `btrfs_backref_iter`, call `btrfs_backref_iter_start` on a bytenr, inspect `cur_key` and pointer offsets, use `btrfs_backref_has_tree_block_info` to skip the non-skinny tree block info record when applicable, and advance with `btrfs_backref_iter_next`.

For backref cache usage, callers initialize `btrfs_backref_cache`, allocate or obtain a current node, add it with `btrfs_backref_add_tree_node`, complete bidirectional links with `btrfs_backref_finish_upper_links`, and release or clean the cache through the provided teardown helpers.

## Dependencies
The header includes kernel type, rbtree, list, slab, and Btrfs UAPI tree definitions, plus Btrfs messages, locking, disk I/O, extent I/O, and ctree definitions. The declarations rely on `struct btrfs_root`, `struct btrfs_path`, `struct extent_buffer`, `struct btrfs_key`, `struct btrfs_data_container`, and several on-disk ref item structures.

## Integration Points
- `backref.c` implements the contracts declared here.
- Extent-tree, qgroup, relocation, fiemap, scrub, and diagnostics code can include this header to resolve logical extents to parents, roots, inodes, paths, or sharedness.
- The callback fields in `btrfs_backref_walk_ctx` integrate external root-id caches and caller-specific pruning without hard-coding those policies into the walker.
- The `DEFINE_FREE(inode_fs_paths, ...)` helper supports scoped cleanup for path containers where the compiler infrastructure supports cleanup attributes.

## Risks
- Several fields in `btrfs_backref_walk_ctx` are caller-initialized invariants. `bytenr`, `extent_item_pos`, `fs_info`, and result-list ownership must be correct or traversal can report incorrect refs or leak resources.
- `time_seq` changes locking and delayed-ref behavior. `BTRFS_SEQ_LAST` uses commit roots and skips delayed refs, which is valid for special qgroup contexts but not a general current-state query.
- `skip_inode_ref_list` improves root/leaf discovery performance but means `ctx->refs` auxiliary pointers will not contain inode lists.
- `btrfs_backref_iter` only supports tree block iteration in the commit root, and callers must distinguish inline from keyed refs using `cur_key`.
- Backref-cache nodes carry many state bits (`processed`, `checked`, `pending`, `detached`, `is_reloc_root`) whose meaning is tied to relocation/cache algorithms; misuse can leave incomplete edge linkage or stale extent-buffer/root references.

## Test/Build Signals
- Header build coverage is provided by any Btrfs object including `backref.h`; type mismatches should surface at compile time across backref, relocation, extent-tree, and ioctl-style users.
- API behavior should be checked through callers that exercise data extent inode iteration, sharedness caching across adjacent leaves, path reconstruction, tree block backref iteration, and relocation backref-cache construction.
- Useful failure signals include callback early-stop propagation, `-ENOMEM` allocation failures, `-ENOENT` for absent refs, `-EUCLEAN` for inconsistent metadata, and cache cleanup assertions.
