# Research: sources/linux/fs/btrfs/extent-tree.h

## Purpose

`extent-tree.h` declares the public interface for Btrfs extent-tree operations implemented primarily by `extent-tree.c`. It exposes allocation policy state, inline backref typing, delayed-ref execution, extent lookup/refcounting, data/tree extent allocation, pin/unpin, snapshot/subtree deletion, discard/trim, and block-group remapping helpers to the rest of the Btrfs filesystem code.

The header is intentionally interface-oriented: it forward declares major Btrfs structures, includes only minimal dependencies, and publishes function prototypes plus the allocator control structure needed by the extent allocator implementation.

## Important APIs/Data Structures

- `enum btrfs_extent_allocation_policy` selects allocator behavior:
  - `BTRFS_EXTENT_ALLOC_CLUSTERED` for free-space-cache/cluster-based allocation.
  - `BTRFS_EXTENT_ALLOC_ZONED` for sequential zoned block groups.
- `struct find_free_extent_ctl` is the allocator's control block. It carries requested sizes (`ram_bytes`, `num_bytes`, `min_alloc_size`, `empty_size`), target block-group flags, search hints, cluster state, delalloc/tree-log/data-relocation booleans, loop and cache state, RAID index, discovered maximum extent/free-space sizes, final `found_offset`, allocation policy, and preferred block-group size class.
- `enum btrfs_inline_ref_type` abstracts whether an inline ref is invalid, tree-block, data, or either acceptable.
- Lookup APIs include `btrfs_lookup_data_extent()` and `btrfs_lookup_extent_info()`.
- Ref APIs include `btrfs_inc_extent_ref()`, `btrfs_free_extent()`, `btrfs_inc_ref()`, `btrfs_dec_ref()`, `btrfs_set_disk_extent_flags()`, and `hash_extent_data_ref()`.
- Allocation APIs include `btrfs_reserve_extent()`, `btrfs_alloc_tree_block()`, `btrfs_alloc_reserved_file_extent()`, and `btrfs_alloc_logged_file_extent()`.
- Space lifecycle APIs include `btrfs_pin_extent()`, `btrfs_pin_extent_for_log_replay()`, `btrfs_free_reserved_extent()`, `btrfs_pin_reserved_extent()`, and `btrfs_finish_extent_commit()`.
- Cleanup and filesystem-operation APIs include `btrfs_drop_snapshot()`, `btrfs_drop_subtree()`, `btrfs_discard_extent()`, `btrfs_trim_fs()`, `btrfs_handle_fully_remapped_bgs()`, and `btrfs_complete_bg_remapping()`.

## Control Flow

Callers reserve raw space with `btrfs_reserve_extent()`, then materialize metadata via `btrfs_alloc_tree_block()` or data via `btrfs_alloc_reserved_file_extent()`. Log replay can record an already logged data extent through `btrfs_alloc_logged_file_extent()`.

Reference changes are queued through `btrfs_inc_extent_ref()` and `btrfs_free_extent()` for generic refs, or through `btrfs_inc_ref()`/`btrfs_dec_ref()` when walking an extent buffer and updating every referenced child/data extent. `btrfs_run_delayed_refs()` is the transaction-level drain point that applies queued ref changes to the extent tree.

Lookup users call `btrfs_lookup_extent_info()` to combine committed extent item state with delayed-ref state, or `btrfs_lookup_data_extent()` for a direct extent item existence check. `btrfs_cross_ref_exist()` checks whether a data extent has references beyond one inode/offset pair, using both committed and delayed refs.

Freed or replayed ranges may be pinned with `btrfs_pin_extent()`, `btrfs_pin_extent_for_log_replay()`, or `btrfs_pin_reserved_extent()` and finally released during `btrfs_finish_extent_commit()`. Error paths can call `btrfs_error_unpin_extent_range()` to unpin without returning space.

Snapshot and relocation cleanup call `btrfs_drop_snapshot()` or `btrfs_drop_subtree()`, which rely on the same ref and extent-freeing primitives exposed here. Discard and trim callers use `btrfs_discard_extent()` and `btrfs_trim_fs()` to pass freed logical or device ranges down to block devices.

## Dependencies

- Includes `<linux/types.h>` for fixed-width kernel integer types and booleans.
- Includes `block-group.h` for block-group flags and size-class types used in `find_free_extent_ctl`.
- Includes `locking.h` for `enum btrfs_lock_nesting`, used by `btrfs_alloc_tree_block()`.
- Forward declarations keep this header decoupled from full definitions of `extent_buffer`, transaction handles, roots, paths, delayed refs, refs, disk keys, free clusters, filesystem info, and inline refs.
- The prototypes depend on many Btrfs-owned types defined elsewhere, including `struct btrfs_root`, `struct btrfs_ref`, `struct btrfs_key`, `struct btrfs_inode`, `struct btrfs_block_group`, and `struct fstrim_range`.

## Integration Points

- Tree modification code uses this header to allocate/free tree blocks and adjust child/data refs when COWing or deleting nodes.
- File extent code uses the reserved/logged file extent APIs and cross-reference checks for reflink, nocow, direct I/O, delalloc, and log replay behavior.
- Transaction code uses `btrfs_run_delayed_refs()`, delayed-ref cleanup accounting, and `btrfs_finish_extent_commit()` during commit and abort cleanup.
- Space management code integrates through block-group allocation policy state, pinning, free-reserved-space handling, discard, trim, and remapping completion.
- Quota/simple-quota accounting enters through owner-root lookup and allocation/free functions that carry owning root and ref-root information.
- Relocation and snapshot deletion enter through `btrfs_drop_snapshot()`, `btrfs_drop_subtree()`, full-backref-aware tree allocation, and data-relocation flags in `find_free_extent_ctl`.
- Zoned mode callers depend on the allocation policy enum and tree-log/data-relocation markers carried in the allocator control structure.

## Risks

- `struct find_free_extent_ctl` is shared allocator state with many interdependent fields. Incorrect initialization can change allocation policy, retry loops, block-group class selection, or final ENOSPC reporting.
- The APIs expose low-level extent ownership primitives; callers must pass correct root IDs, parents, owners, offsets, levels, and reserved lengths or extent-tree backrefs will become inconsistent.
- Many functions are transaction-sensitive. Calling mutating APIs with the wrong transaction state can leak reservations, fail to run delayed refs, or force transaction aborts.
- Tree-log and relocation roots have special behavior that ordinary callers must not accidentally trigger or bypass.
- The header forward-declares most types, so compile errors may appear in users that lack the full type definitions required for inline use or stack allocation.
- Pin/unpin and free-reserved APIs require correct block-group lookup ranges and matching reservation accounting; mismatches affect ENOSPC and free-space correctness.

## Test/Build Signals

- This header must compile in any Btrfs translation unit that needs extent allocation/refcounting without pulling in unnecessary full definitions; minimal includes are a build signal.
- Type/API drift is caught by compiling users of transaction, root, inode, relocation, tree-log, trim, and block-group paths against these prototypes.
- `enum btrfs_extent_allocation_policy`, `enum btrfs_inline_ref_type`, and `struct find_free_extent_ctl` must remain synchronized with `extent-tree.c` switch statements and inline-ref validation.
- Functional coverage should exercise callers of allocation, delayed refs, snapshot deletion, log replay pinning, trim/discard, relocation, and block-group remapping because this header is the shared contract for those flows.
- No tests are declared by the header itself; meaningful validation comes from Btrfs build configurations and runtime tests that include both metadata and data extent operations.
