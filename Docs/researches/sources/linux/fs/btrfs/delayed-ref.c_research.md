# Research: sources/linux/fs/btrfs/delayed-ref.c

## Purpose
This file implements delayed extent back-reference tracking for Btrfs transactions. It queues extent reference additions, drops, new extent accounting, and extent-op updates so extent tree changes can be merged, ordered, reserved, and processed later instead of being performed immediately in deep btree modification paths.

## Important APIs and Data Structures
The global slab caches allocate `struct btrfs_delayed_ref_head`, `struct btrfs_delayed_ref_node`, and `struct btrfs_delayed_extent_op`. Public APIs include reservation helpers (`btrfs_check_space_for_delayed_refs()`, `btrfs_update_delayed_refs_rsv()`, `btrfs_delayed_refs_rsv_refill()`), ref constructors (`btrfs_init_tree_ref()`, `btrfs_init_data_ref()`), insertion APIs (`btrfs_add_delayed_tree_ref()`, `btrfs_add_delayed_data_ref()`, `btrfs_add_delayed_extent_op()`), selection APIs (`btrfs_select_ref_head()`, `btrfs_select_delayed_ref()`), lookup helpers, merge helpers, cleanup, and slab init/exit.

## Control Flow
Callers initialize a generic `struct btrfs_ref`, allocate a delayed ref node and head, reserve xarray slots, optionally create qgroup trace records, then insert or merge the head into `transaction->delayed_refs.head_refs`. Each head tracks net ref count modifications for one extent, while individual refs are ordered in an rbtree and add refs are also kept on `ref_add_list` so additions run before drops. Existing heads are updated in place, including extent-op merging and pending checksum deletion accounting. Selection marks a head as processing, locks it, then returns individual refs in a safe order. Cleanup drains trees, handles reserved extent accounting for abort paths, destroys qgroup records, and drops references.

## Dependencies
The implementation depends on Btrfs transactions, extent tree accounting, qgroup tracing, delayed block reservations, checksum leaf estimation, tree modification log sequence checks, xarrays, rbtrees, list handling, spinlocks, mutexes, slab caches, and zoned metadata reservation limits.

## Integration Points
Extent allocation and free paths enqueue delayed data or tree refs through this file. Transaction commit and delayed-ref runners select heads and refs for actual extent tree updates. Qgroup accounting consumes dirty extent records traced here. Space reservation logic uses delayed refs reserve sizing to avoid relying on the global reserve during commit. Tree-mod-log readers constrain merging and processing by sequence number.

## Risks
Correctness depends on preserving ref ordering, merging only compatible refs, and preventing ref count from temporarily reaching zero while add refs are still queued. Head locking deliberately drops and reacquires the delayed-ref root spinlock, so `tracked` and refcounts protect against use-after-free. 32-bit xarray index limits reject high bytenrs. Pending checksum deletion and reserved extent accounting must be updated when a head's net ref modification crosses zero.

## Test and Build Signals
Build coverage requires delayed-ref slab creation and users from extent allocation, transaction commit, and qgroup code. Runtime signals include clean transaction abort cleanup, no delayed refs reserve leaks, correct backrefs after snapshot/delete/fsstress workloads, qgroup consistency checks, successful 32-bit overflow handling where applicable, and no warnings from tree-mod-log delayed sequence checks.
