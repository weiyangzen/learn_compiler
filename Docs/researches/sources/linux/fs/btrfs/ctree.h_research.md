# Research: sources/linux/fs/btrfs/ctree.h

## Purpose

`ctree.h` declares the core in-memory Btrfs tree interfaces and data structures used by metadata code. It defines path traversal state, root state bits, the large `struct btrfs_root`, helper structures for extent replacement and dropping, size calculations for nodes/leaves/items, and the public API for C-tree search, traversal, COW, insertion, deletion, and item mutation.

## Important APIs/Data Structures

- Readahead enum values `READA_NONE`, `READA_BACK`, `READA_FORWARD`, and `READA_FORWARD_ALWAYS` configure search-time tree readahead.
- `struct btrfs_path` records extent buffers, slots, locks, reada mode, lowest level, and search behavior flags such as `keep_locks`, `skip_locking`, `search_commit_root`, `need_commit_sem`, `search_for_split`, and `nowait`.
- `BTRFS_PATH_AUTO_FREE` and `BTRFS_PATH_AUTO_RELEASE` provide cleanup-attribute wrappers for heap and stack path lifetimes.
- Root state bits describe transaction setup, shareability, dirty tracking, defrag, forced COW, deletion, log-tree state, orphan/drop state, qgroup flushing, and relocation lockdep reset state.
- `struct btrfs_qgroup_swapped_blocks` records relocated tree block pairs for qgroup delayed subtree tracing.
- `struct btrfs_root` holds the root extent buffers, root item/key, filesystem pointer, log state, dirty lists, inode and delayed-node xarrays, delalloc and ordered extent lists, relocation state, snapshot/dedupe/send counters, qgroup reservations, swapfile count, and debug/sanity fields.
- `struct btrfs_replace_extent_info` and `struct btrfs_drop_extents_args` describe higher-level file extent replacement/drop operations.
- `struct btrfs_item_batch` describes multi-item insert requests.

The header exports C-tree functions including `btrfs_search_slot()`, `btrfs_search_old_slot()`, `btrfs_search_slot_for_read()`, `btrfs_search_forward()`, `btrfs_find_next_key()`, `btrfs_next_leaf()`, `btrfs_next_item()`, `btrfs_insert_empty_items()`, `btrfs_insert_item()`, `btrfs_del_items()`, `btrfs_cow_block()`, `btrfs_force_cow_block()`, and item edit helpers.

## Control Flow

Callers generally allocate a `btrfs_path`, use one of the search helpers to populate its `nodes[]` and `slots[]`, operate on the returned leaf or internal level, then release/free the path. Insertions use `btrfs_search_slot()` with positive `ins_len`, deletion preparation uses negative `ins_len`, and read-only lookups use zero. The inline `btrfs_next_leaf()` and `btrfs_next_item()` wrap the historical traversal APIs with `time_seq` zero.

Root helpers provide cheap state access. Log transaction fields use `READ_ONCE()` and `WRITE_ONCE()` wrappers because some paths read them without taking `log_mutex`. Size helpers derive leaf data, maximum item, node pointer, and xattr capacities from `fs_info->nodesize`.

Iteration can use `btrfs_for_each_slot()`, which starts with `btrfs_search_slot()` and advances with `btrfs_get_next_valid_item()` while incrementing the leaf slot.

## Dependencies

This header includes kernel cleanup, spinlock, rbtree, mutex, waitqueue, list, atomic, xarray, and refcount support. It imports on-disk tree definitions from `uapi/linux/btrfs_tree.h` and local locking/accessor helpers from `locking.h` and `accessors.h`.

Many types referenced by `struct btrfs_root` are defined elsewhere in the Btrfs tree, including extent buffers, extent IO trees, block reservations, delayed nodes, roots, transactions, qgroups, and lock primitives. The header therefore acts as a shared contract across most Btrfs metadata code.

## Integration Points

- `ctree.c` implements most function prototypes in this header.
- Defrag uses root state bits, root defrag progress fields, paths, search/traversal helpers, and COW functions.
- Compression includes this header to access root/filesystem context through inodes and extent maps.
- Transaction, logging, relocation, qgroup, inode, file-item, and extent-tree code consume `struct btrfs_root`, `struct btrfs_path`, and the search/edit APIs.
- Cleanup macros integrate with compiler cleanup attributes to reduce manual path cleanup in callers.

## Risks

- `struct btrfs_root` is shared across many subsystems; field locking rules are local to each subsystem and must be respected by callers.
- Path flags materially change locking and lifetime semantics. For example, `skip_locking`, `search_commit_root`, `need_commit_sem`, `keep_locks`, and `nowait` are not interchangeable.
- `BTRFS_ROOT_SHAREABLE` conflicts with dirty-list tracking and changes COW/balance semantics.
- Inline key comparison differs by endianness; the little-endian path casts disk keys directly, relying on disk and CPU order matching.
- `btrfs_for_each_slot()` mixes `0`, `1`, and negative return conventions; callers should store the iterator result separately, as the comment recommends.
- Item batch callers must pass sorted keys and correct `total_data_size`; the implementation trusts these inputs for leaf layout.

## Test/Build Signals

- Compile coverage should validate that all forward declarations and included accessor/locking types remain sufficient for the inline helpers.
- Runtime path misuse appears as assertions in `ctree.c`, especially around locks, slots, and tree levels.
- Useful tests should exercise path auto-free/auto-release usage, slot iteration return handling, root state predicates, item batch insertion, read-only and mutating searches, commit-root searches, and nowait behavior.
