# Research: sources/linux/fs/btrfs/ctree.c

## Purpose

`ctree.c` implements core Btrfs B-tree mechanics: path allocation and release, root block access, copy-on-write of tree blocks, key comparison and binary search, top-down search with locking and readahead, node and leaf balancing, item insertion/deletion/splitting/resizing, old-tree traversal through the tree-mod log, and ctree cache initialization. It is the central implementation behind the API declared in `ctree.h`.

## Important APIs/Data Structures

- `btrfs_alloc_path()`, `btrfs_release_path()`, and `btrfs_free_path()` manage `struct btrfs_path` objects from `btrfs_path_cachep`.
- `btrfs_root_node()` safely takes a reference to the current root extent buffer using RCU/refcount retry.
- `btrfs_copy_root()`, `btrfs_force_cow_block()`, and `btrfs_cow_block()` implement tree-block COW and root copying.
- `btrfs_comp_cpu_keys()`, `btrfs_comp_keys()`, and `btrfs_bin_search()` implement key ordering and slot lookup.
- `btrfs_search_slot()` is the main search and mutation-preparation routine.
- `btrfs_search_old_slot()`, `btrfs_next_old_leaf()`, and `btrfs_next_old_item()` traverse historical tree state with the tree-mod log.
- `btrfs_search_slot_for_read()`, `btrfs_search_backwards()`, `btrfs_get_next_valid_item()`, `btrfs_search_forward()`, and `btrfs_find_next_key()` provide read-oriented traversal helpers.
- `btrfs_set_item_key_safe()`, `btrfs_split_item()`, `btrfs_truncate_item()`, `btrfs_extend_item()`, `btrfs_insert_empty_items()`, `btrfs_insert_item()`, `btrfs_duplicate_item()`, `btrfs_del_ptr()`, and `btrfs_del_items()` mutate leaf items and node pointers.
- `btrfs_leaf_free_space()` calculates remaining leaf capacity.

Important local helpers include leaf data/item move wrappers, `update_ref_for_cow()`, `should_cow_block()`, `read_block_for_search()`, `setup_nodes_for_search()`, `split_node()`, `split_leaf()`, `push_leaf_left()`, `push_leaf_right()`, `balance_level()`, and `fixup_low_keys()`.

## Control Flow

The ordinary lookup path is `btrfs_search_slot()`. It determines the needed write-lock level from `ins_len`, COW, and path flags, locks or references the root, descends by binary searching each node, reads children with parent checks, and restarts when it must change lock strength or drop locks for IO. If modification is requested, it COWs blocks before editing them and calls `setup_nodes_for_search()` to split full nodes on insert or rebalance sparse nodes on delete. At leaf level it calls `search_leaf()`, which may unlock upper levels early for safe insertions and calls `split_leaf()` if the leaf lacks space.

COW flow starts with `btrfs_cow_block()`, which rejects deleted roots and stale transactions, checks whether COW is necessary for the current transaction, traces qgroup subtrees, then delegates to `btrfs_force_cow_block()`. The force path allocates a new tree block, copies the old block, updates backrefs through `update_ref_for_cow()`, updates relocation hooks for shareable roots, changes the root pointer or parent pointer, frees the old block as appropriate, marks the new block dirty, and returns it locked.

Insertion flow uses top-down room making. Full internal nodes can push pointers left or right before splitting. Leaf insertion can push items to siblings, create a new root, split once, or double split for large middle inserts. Once space exists, `setup_items_for_insert()` shifts item metadata and data payloads inside the leaf and writes the new item descriptors.

Deletion flow removes item data and descriptors with `btrfs_del_items()`. Empty non-root leaves are removed through `btrfs_del_leaf()`. Sparse leaves attempt to push all items into left and right siblings to reduce fragmentation. Internal nodes are balanced by `balance_level()` before descending for deletes.

Traversal helpers release and reacquire paths as needed. Forward traversal can skip subtrees below a minimum generation, which is used by defrag and logging. Historical traversal rewinds extent buffers through the tree-mod log.

## Dependencies

Direct kernel dependencies include scheduler, slab, rbtree, mm, and error-injection APIs. Btrfs-local dependencies include `messages.h`, `ctree.h`, `disk-io.h`, `transaction.h`, `print-tree.h`, `locking.h`, `volumes.h`, `qgroup.h`, `tree-mod-log.h`, `tree-checker.h`, `fs.h`, `accessors.h`, `extent-tree.h`, `extent_io.h`, `relocation.h`, and `file-item.h`.

The file depends heavily on extent-buffer accessors, transaction state, tree block allocation/free, delayed backrefs, root dirty tracking, qgroup tracing, relocation COW hooks, tree-mod-log recording, and lock helpers.

## Integration Points

- Almost every metadata user enters through `btrfs_search_slot()` or an insertion/deletion helper declared in `ctree.h`.
- Defrag uses `btrfs_search_forward()`, `btrfs_find_next_key()`, `btrfs_search_slot()`, and `btrfs_force_cow_block()` to relocate leaves.
- Compression and other subsystems include `ctree.h` for `struct btrfs_root`, path helpers, key helpers, and root predicates.
- Snapshot and relocation paths use root copying, block sharing checks, and COW/backref behavior.
- Send and historical readers use commit-root and tree-mod-log search modes.
- The module-level init/exit functions create and destroy the `btrfs_path` slab cache.

## Risks

- Locking is restart-heavy and path-sensitive. Incorrect path flags, lock levels, or failure to release paths can deadlock or expose stale extent buffers.
- Key order invariants are enforced with `BUG()` in several mutation helpers, so callers must only request order-preserving key updates and item operations.
- COW requires a running transaction matching filesystem generation; mismatches abort the transaction with `-EUCLEAN`.
- Backref update logic differs for shareable roots, relocation roots, full backrefs, and last references; mistakes risk metadata leaks or corruption.
- Leaf item layout is compact and bidirectional: item descriptors grow forward and data grows backward. Offset mistakes can corrupt entire leaves.
- Several corruption checks abort transactions after printing trees or critical diagnostics; these paths are intentionally fatal to preserve filesystem consistency.

## Test/Build Signals

- `btrfs_ctree_init()` returns `-ENOMEM` if the path slab cache cannot be created; `btrfs_ctree_exit()` destroys it.
- Error injection is enabled for `btrfs_cow_block()` and `btrfs_search_slot()`, providing targeted failure testing.
- Runtime assertions and warnings cover generation consistency, lock state, item bounds, sibling key ordering, free-space non-negativity, transaction identity, and root deletion state.
- Meaningful tests should cover search exact/missing slots, insertion into full leaves/nodes, deletion and leaf removal, root height increase/decrease, COW of shareable and non-shareable roots, historical traversal, forward search with `min_trans`, nowait read behavior, and ENOSPC/error-injection recovery.
