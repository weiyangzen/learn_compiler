# Research: sources/linux/fs/btrfs/extent-tree.c

## Purpose

`extent-tree.c` implements the core Btrfs extent ownership, reference, allocation, free, pin/unpin, discard, trim, and snapshot-drop machinery. It is responsible for maintaining extent tree items and backreferences, translating high-level ref changes into delayed refs, reserving physical logical ranges from block groups, recording newly allocated extents, returning freed extents to free-space tracking, and walking trees during snapshot/subtree deletion.

The file is transaction-centered: most mutating APIs take `struct btrfs_trans_handle *` and either queue delayed refs or update extent-tree/free-space-tree/block-group accounting directly while preserving transaction abort semantics on corruption or update failures.

## Important APIs/Data Structures

- Public lookup and ref APIs: `btrfs_lookup_data_extent()`, `btrfs_lookup_extent_info()`, `btrfs_get_extent_inline_ref_type()`, `hash_extent_data_ref()`, `btrfs_inc_extent_ref()`, `btrfs_free_extent()`, `btrfs_inc_ref()`, `btrfs_dec_ref()`, and `btrfs_cross_ref_exist()`.
- Delayed-ref execution APIs: `btrfs_run_delayed_refs()` and `btrfs_cleanup_ref_head_accounting()` process `struct btrfs_delayed_ref_head`, `struct btrfs_delayed_ref_node`, and `struct btrfs_delayed_extent_op` objects from the transaction delayed-ref tree.
- Allocation APIs: `btrfs_reserve_extent()`, `btrfs_alloc_tree_block()`, `btrfs_alloc_reserved_file_extent()`, `btrfs_alloc_logged_file_extent()`, `btrfs_free_reserved_extent()`, and `btrfs_pin_reserved_extent()`.
- Commit/free-space APIs: `btrfs_pin_extent()`, `btrfs_pin_extent_for_log_replay()`, `btrfs_exclude_logged_extents()`, `btrfs_finish_extent_commit()`, `btrfs_error_unpin_extent_range()`, `btrfs_discard_extent()`, and `btrfs_trim_fs()`.
- Snapshot/subtree APIs: `btrfs_free_tree_block()`, `btrfs_drop_snapshot()`, and `btrfs_drop_subtree()`.
- Remap APIs: `btrfs_complete_bg_remapping()` and `btrfs_handle_fully_remapped_bgs()`.
- Main internal alloc state is `struct find_free_extent_ctl`, defined in the header. The C file fills it with allocation size, profile, policy, loop phase, cached-space state, cluster pointer, hint, found offset, and fragmentation accounting.
- `enum btrfs_loop_type` models allocator escalation: cache nowait, cache wait, unset size class, chunk allocation, wrong size class, and no empty-size fallback.
- `struct walk_control` drives snapshot deletion with per-level refs/flags, progress keys, stage, level, shared-level, lock behavior, and readahead counters.
- Extent/backref items are manipulated through on-disk structures such as `struct btrfs_extent_item`, `struct btrfs_extent_inline_ref`, `struct btrfs_extent_data_ref`, `struct btrfs_shared_data_ref`, `struct btrfs_tree_block_info`, and `struct btrfs_extent_owner_ref`.

## Control Flow

Extent lookup starts by selecting the appropriate extent root with `btrfs_extent_root(fs_info, bytenr)`. `btrfs_lookup_extent_info()` searches either `BTRFS_METADATA_ITEM_KEY` or `BTRFS_EXTENT_ITEM_KEY`, handles skinny-metadata fallback to old extent items, validates item size/refcount, reads flags and simple-quota owner refs, then merges pending delayed-ref-head `ref_mod` and delayed extent-op flags under delayed-ref locks.

Backreference management has two representations. Inline refs live inside extent items and are found by `lookup_inline_extent_backref()`, which validates inline ref type and ordering, optionally reserves extension space, and returns `-EAGAIN` when the item is too large or adjacent keyed refs exist. Keyed refs live as separate `BTRFS_EXTENT_DATA_REF_KEY`, `BTRFS_SHARED_DATA_REF_KEY`, `BTRFS_TREE_BLOCK_REF_KEY`, or `BTRFS_SHARED_BLOCK_REF_KEY` items. `lookup_extent_backref()` tries inline first and falls back to keyed data/tree ref lookup.

Adding refs flows through `btrfs_inc_extent_ref()` into delayed refs. When delayed refs are run, `__btrfs_inc_extent_ref()` first tries `insert_inline_extent_backref()`. If inline insertion cannot fit, it updates the extent item refcount and inserts a keyed ref. New reserved extents bypass that path: `run_delayed_data_ref()` and `run_delayed_tree_ref()` call `alloc_reserved_file_extent()` or `alloc_reserved_tree_block()` when the delayed-ref head still owns a reserved extent insertion.

Dropping refs flows through `btrfs_free_extent()` into delayed refs, except tree-log extents are pinned immediately. `__btrfs_free_extent()` locates the matching backref, finds the owning extent item, validates refcounts and item layout, decrements or removes inline/keyed refs, and if the extent loses its last ref deletes the extent item plus any adjacent keyed ref. Last-ref cleanup removes csums, raid-stripe-tree extents, remap-tree entries, records simple-quota deltas, adds the range to the free-space tree, and updates block-group accounting.

Delayed-ref execution starts at `btrfs_run_delayed_refs()`. It skips aborted transactions and free-space-tree creation, selects delayed-ref heads, merges refs, runs each selected ref through `run_one_delayed_ref()`, releases delayed-ref reservation accounting, then cleans up empty heads and pending extent ops. With `min_bytes == U64_MAX`, it also creates pending block groups and loops until no delayed-ref heads remain.

Allocation starts at `btrfs_reserve_extent()`, which derives an allocation profile from the root and data/metadata class, sets tree-log/data-relocation flags, and calls `find_free_extent()`. The allocator selects clustered or zoned policy, prepares hints/clusters/active-zone hints, iterates block groups by RAID index, caches block groups as needed, checks size class and read-only/remapped state, then attempts either clustered/free-space-cache allocation or zoned sequential allocation. If no fit is found, `find_free_extent_update_loop()` escalates through cache waiting, unset size classes, chunk allocation, wrong size class, and finally no-empty-size retry; `btrfs_reserve_extent()` may halve `num_bytes` down to `min_alloc_size` on `-ENOSPC`.

Tree-block allocation uses `btrfs_alloc_tree_block()`: consume a block reserve, reserve an extent, initialize a new locked `extent_buffer`, set reloc full-backref state when needed, and queue a delayed tree ref with an optional delayed extent op for flags/tree-block key. On failure it frees the buffer, reserved extent, and block reserve.

Pinning and commit cleanup move ranges through in-memory pinned state before they become free space. `pin_down_extent()` updates block-group/space-info pinned and reserved counters and marks the transaction `pinned_extents` tree. `btrfs_finish_extent_commit()` optionally discards pinned ranges, clears dirty pinned state, unpins back to free space or readonly/zone-unusable accounting, schedules async discard, and discards/deletes block groups from the transaction's deleted list.

Snapshot deletion uses `btrfs_drop_snapshot()` and the `walk_control` state machine. `walk_down_tree()` and `walk_up_tree()` traverse the tree while switching between `DROP_REFERENCE` and `UPDATE_BACKREF`. Shared nodes may require converting child refs to `FULL_BACKREF` before normal drops continue. Progress is written into `root_item->drop_progress` and `drop_level` so long operations can stop and resume. `btrfs_drop_subtree()` reuses the same walker for relocation subtree cleanup.

Discard/trim flow is split by logical extent and device free space. `btrfs_discard_extent()` maps a logical range to discard stripes, handles zoned reset, device replace target discard, missing/degraded devices, and unsupported discard. `btrfs_trim_fs()` trims cached block-group free ranges, then `btrfs_trim_free_extents()` walks devices by UUID order to trim unallocated device ranges in throttled chunks.

## Dependencies

- Linux kernel facilities: scheduling, signals, page/writeback, block devices, sorting, RCU, kthreads, slab allocation, ratelimits, percpu counters, lockdep, CRC32C, rbtrees/xarrays/list state via included Btrfs headers.
- Core Btrfs tree and transaction dependencies: `ctree.h`, `transaction.h`, `disk-io.h`, `accessors.h`, `root-tree.h`, `file-item.h`, `orphan.h`, and `tree-checker.h`.
- Allocation/accounting dependencies: `block-group.h`, `free-space-cache.h`, `free-space-tree.h`, `space-info.h`, `block-rsv.h`, `discard.h`, `volumes.h`, `raid56.h`, `raid-stripe-tree.h`, and `zoned.h`.
- Reference/quota/integrity dependencies: `qgroup.h`, `ref-verify.h`, `relocation.h`, `dev-replace.h`, and delayed-inode infrastructure.
- The implementation relies heavily on Btrfs helper accessors rather than direct struct field interpretation for on-disk items.

## Integration Points

- Transactions: delayed refs are queued and processed inside `struct btrfs_transaction`; many errors call `btrfs_abort_transaction()`.
- Extent roots: all extent item searches are routed through `btrfs_extent_root()` and handle missing roots as `-EUCLEAN`.
- Free-space tree/cache: allocation consumes free-space-cache ranges and reserved bytes; freeing adds ranges to the free-space tree and updates block-group state.
- Block groups and space-info: allocation, pinning, unpinning, trimming, remapping, and zone handling update `struct btrfs_block_group` and `struct btrfs_space_info` counters under their locks.
- Quotas: simple quota owner refs and qgroup tracing/deltas are recorded when allocating/freeing data and tree blocks, dropping snapshots, or cleaning delayed-ref heads.
- Tree logging/replay: tree-log roots reserve dedicated zoned block groups, tree-log blocks are pinned rather than inserted into the extent tree, and logged extents are excluded from free space during replay.
- Relocation/remap: relocation roots trigger full backrefs and owning-root adjustments; remap-tree refs can be dropped into the free-space tree without normal extent item deletion.
- Device layer: discard and trim map logical ranges to devices, account for device replace, zoned reset, missing devices, and per-device alloc state.
- Trace/debug hooks: tracepoints such as `trace_btrfs_find_free_extent()`, `trace_btrfs_reserve_extent()`, `trace_run_delayed_*()`, and reserved extent tracepoints expose allocator/ref execution behavior.

## Risks

- Backref correctness is critical. Inline and keyed refs must stay ordered and refcounts must match extent-item counts; mismatches lead to `-EUCLEAN`, transaction aborts, and leaf dumps.
- Delayed-ref locking is delicate. Code often combines extent-tree leaf locks, delayed-ref root spinlocks, head mutexes, and head spinlocks to avoid races with ref flushing.
- Allocation fallback behavior affects ENOSPC handling and latency. Caching, clustered allocation, size classes, chunk allocation, and minimum-size retries can change both performance and allocation success.
- Zoned allocation has special constraints for sequential writes, active zones, tree-log and data-relocation dedicated block groups, and write-pointer safety.
- Snapshot deletion unlocks and relocks nodes while assuming the root is not mutated by others; stale progress or owner/ref mismatches can corrupt accounting.
- Commit unpin errors happen after superblocks may have been written. The code records the first unpin error but still tries to unpin all ranges.
- Discard/trim paths intentionally continue past many device/block-group failures; callers must inspect returned first errors and updated `range->len`.
- Simple quota owner refs are optional for old extents. Free accounting must tolerate absent owner refs without inventing ownership.
- Several paths use `BUG_ON`, `ASSERT`, and `WARN_ON`, meaning invariant violations may be fatal in debug/assert builds or very noisy in production.

## Test/Build Signals

- Build-time feature gates visible in this file include `CONFIG_BTRFS_DEBUG`, `CONFIG_BTRFS_ASSERT`, `CONFIG_BTRFS_FS_RUN_SANITY_TESTS`, and the disabled `SCRAMBLE_DELAYED_REFS` stress option.
- Sanity-test mode short-circuits tree-block allocation through `root->alloc_bytenr`, indicating unit/sanity tests can exercise allocation without normal extent reservation.
- Runtime diagnostics include `btrfs_err()`, `btrfs_warn()`, ratelimited warnings, `btrfs_print_leaf()`, `WARN_ON`, `ASSERT`, and transaction aborts on corruption.
- Tracepoints cover allocator search loops, block-group selection, cluster reservations, delayed-ref execution, and reserved extent alloc/free, providing observability for tests and perf investigations.
- Error returns consistently include `-ENOMEM`, `-ENOSPC`, `-EUCLEAN`, `-EIO`, `-EAGAIN`, `-EINVAL`, `-ERESTARTSYS`, and `-EOPNOTSUPP`, which are important cases for fault-injection and fstests-style coverage.
- No standalone test target is defined in this source file; validation depends on kernel/Btrfs build coverage, Btrfs sanity tests, runtime assert/debug configs, and filesystem operation tests that exercise allocation, snapshot deletion, trim, log replay, relocation, and delayed refs.
