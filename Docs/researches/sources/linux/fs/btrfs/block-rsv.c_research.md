# Research: sources/linux/fs/btrfs/block-rsv.c

## Purpose

`block-rsv.c` implements Btrfs metadata block reserves. A block reserve is a bucket with a desired `size` and currently held `reserved` bytes, backed by a `btrfs_space_info`. The file provides the mechanics for reserving metadata bytes, consuming them for tree block allocations, releasing excess, migrating bytes between reserves, initializing global/root-specific reserve wiring, and selecting the reserve used by tree modifications.

The file’s introductory comment is the best design summary: reservations are intentionally pessimistic, grouped by operation type, and the global reserve exists as an overflow path for hard-to-predict metadata updates.

## Important APIs and Data Structures

- `block_rsv_release_bytes()` is the core release helper. It shrinks `block_rsv->size`, caps `reserved` to the new size, optionally moves surplus bytes into a destination reserve, frees the remaining surplus from `space_info->bytes_may_use`, and reports qgroup bytes to release.
- `btrfs_block_rsv_migrate()` consumes bytes from one reserve and adds them to another.
- `btrfs_init_block_rsv()` and `btrfs_init_metadata_block_rsv()` initialize reserve state and bind metadata reserves to metadata `space_info`.
- `btrfs_alloc_block_rsv()` and `btrfs_free_block_rsv()` dynamically allocate/free temporary reserve objects.
- `btrfs_block_rsv_add()` reserves metadata bytes from `space_info` and increases both `size` and `reserved`.
- `btrfs_block_rsv_refill()` tops up `reserved` without increasing `size`.
- `btrfs_block_rsv_check()` verifies that a reserve has at least a percentage of its size.
- `btrfs_block_rsv_release()` releases bytes and routes excess toward delayed refs or global reserve when appropriate.
- `btrfs_block_rsv_use_bytes()` subtracts bytes from `reserved` for a tree block allocation.
- `btrfs_block_rsv_add_bytes()` adds already-accounted bytes to a reserve and optionally grows `size`.
- `btrfs_update_global_block_rsv()` calculates and fills the global reserve based on global tree sizes, feature roots, unlink fallback needs, delayed-ref bytes, and a 512 MiB cap.
- `btrfs_init_root_block_rsv()` maps tree roots to the reserve they should use: delayed refs for extent/csum/free-space/block-group/stripe roots, global for root/dev/quota roots, chunk for chunk root, treelog for log root, and remap for remap root.
- `btrfs_init_global_block_rsv()` binds all filesystem-level reserves to their correct `space_info`, including dedicated tree-log subgroup behavior on zoned filesystems.
- `btrfs_use_block_rsv()` chooses and consumes the reserve for tree block allocation, with fallbacks to direct no-flush reservation, global reserve, and emergency flush reservation.
- `btrfs_check_trunc_cache_free_space()` verifies a reserve can support truncating a free-space cache and updating its inode.

The main data structure is `struct btrfs_block_rsv` from `block-rsv.h`: `size`, `reserved`, `space_info`, `lock`, `full`, `failfast`, `type`, and qgroup reservation mirrors.

## Control Flow

Normal reservation starts at `btrfs_block_rsv_add()` or `btrfs_block_rsv_refill()`. Both call `btrfs_reserve_metadata_bytes()` on the reserve’s `space_info`; success is reflected under `block_rsv->lock` by increasing `reserved`, and for `add()` also increasing `size`.

Tree block allocation calls `btrfs_use_block_rsv()`. It first selects a reserve with `get_block_rsv()`: shareable roots, uuid root, and csum additions use the transaction reserve; otherwise the root reserve is used; otherwise the empty reserve is the fallback. If the chosen reserve has bytes, `btrfs_block_rsv_use_bytes()` subtracts the block size. If that fails, failfast reserves return immediately, global reserves get one size recalculation, and normal reserves attempt direct metadata reservation without flushing.

If no-flush reservation fails, log-tree updates fail immediately so fsync can fall back to a transaction commit rather than consuming emergency/global metadata. Other callers may consume the global reserve if it has the same `space_info`, and as a final attempt call `btrfs_reserve_metadata_bytes()` with `BTRFS_RESERVE_FLUSH_EMERGENCY`.

Finishing or unwinding calls `btrfs_block_rsv_release()`. Delayed-ref reserves release excess toward the global reserve; other reserves release toward the delayed-ref reserve when it is not full and has matching `space_info`; anything still surplus is freed from `bytes_may_use`.

Global initialization is two-step. `btrfs_init_global_block_rsv()` binds reserves to system, metadata remap, metadata, or zoned tree-log space infos, then calls `btrfs_update_global_block_rsv()`. The update computes a target size from used bytes in important global roots and minimum metadata units, adjusts `space_info->bytes_may_use`, marks the reserve full if appropriate, and can force metadata chunk allocation when the reserve target approaches total metadata space.

## Dependencies

The file includes Btrfs core, space-info, transaction, block-group, filesystem, and accessor headers. It relies on metadata space reservation APIs (`btrfs_reserve_metadata_bytes()`, `btrfs_space_info_update_bytes_may_use()`, `btrfs_space_info_free_bytes_may_use()`), delayed-ref sizing helpers, root item accessors, global root iteration, feature flag checks, qgroup release plumbing, and lock-protected `space_info` counters.

Kernel dependencies include spinlocks, rb-tree iteration, error pointers, allocation with `GFP_NOFS`, and warning macros.

## Integration Points

- Extent/tree allocation calls `btrfs_use_block_rsv()` before allocating tree blocks.
- Transaction setup and commit paths use transaction, delayed-ref, chunk, remap, tree-log, delayed-item, and global reserves.
- Root initialization calls `btrfs_init_root_block_rsv()` so later tree modifications charge the correct reserve.
- Chunk allocation in `block-group.c` reserves system metadata through the chunk block reserve.
- Free-space cache truncation checks the global reserve through `btrfs_check_trunc_cache_free_space()`.
- Zoned mode integration appears in `btrfs_init_global_block_rsv()`, where the tree-log reserve may point at a dedicated subgroup.

## Risks

- Reserve `size` and `reserved` must remain consistent under `block_rsv->lock`; incorrect direct updates can strand bytes in `bytes_may_use` or cause false ENOSPC.
- Release routing between delayed refs and global reserve depends on matching `space_info`; moving bytes across space infos would corrupt accounting.
- `btrfs_use_block_rsv()` intentionally refuses global/emergency fallback for log-tree updates. Changing that can make fsync consume metadata needed for transaction completion.
- The global reserve update directly changes `space_info->bytes_may_use` under both `sinfo->lock` and `block_rsv->lock`; lock ordering must remain stable.
- `failfast` reserves are used for unbounded operations such as truncate/iput. Ignoring failfast can create long retries or unexpected ENOSPC handling.
- Qgroup reservation mirrors are adjusted inside release logic; bugs can desynchronize qgroup metadata accounting from block reserve accounting.

## Test/Build Signals

- Build coverage should include zoned and non-zoned configurations because tree-log reserve space-info selection differs.
- ENOSPC stress tests should cover normal reservations, refills, global reserve fallback, emergency flush fallback, and failfast temporary reserve behavior.
- Fsync/log-tree tests should confirm log-tree allocation failure falls back cleanly instead of consuming global reserve.
- Transaction teardown should leave filesystem reserves empty where `btrfs_release_global_block_rsv()` warns for nonzero transaction/chunk/remap/delayed reserves.
- Space accounting tests should watch `bytes_may_use`, delayed-ref reserve fullness, global reserve fullness, and ticket granting after reserve shrink/growth.
