# Research: sources/linux/fs/btrfs/relocation.c

## Purpose

`relocation.c` implements Btrfs block-group relocation. It supports the legacy relocation-root/data-reloc-inode algorithm and the remap-tree relocation algorithm. Relocation is used by balance, shrink, profile conversion, and space compaction to move every extent out of a target block group so that the group can be removed, converted, or reused safely.

## Important APIs and Data Structures

- `struct reloc_control` is the central per-relocation state: target block group, extent root, data relocation inode, temporary block reserve, backref cache, data extent cluster, processed block bitmap, relocation-root mapping tree, relocation-root lists, dirty subvolume list, metadata reservation counters, search position, stage, and behavior flags.
- `struct mapping_tree` and `struct mapping_node` map source root bytenrs to relocation roots with an rb-tree protected by a spinlock.
- `struct tree_block` records tree extents queued for relocation, including bytenr, owner, first key, level, and whether the key is already known.
- `struct file_extent_cluster` batches adjacent data extents so relocation preserves extent boundaries while reducing writeback overhead.
- `enum reloc_stage` separates legacy relocation into `MOVE_DATA_EXTENTS` and `UPDATE_DATA_PTRS`.
- Public entry points include `btrfs_relocate_block_group()`, `btrfs_recover_relocation()`, `btrfs_init_reloc_root()`, `btrfs_update_reloc_root()`, `find_reloc_root()`, `btrfs_should_ignore_reloc_root()`, `btrfs_reloc_cow_block()`, `btrfs_reloc_clone_csums()`, snapshot hooks, and remap-tree helpers.
- Remap-tree helpers manage `BTRFS_IDENTITY_REMAP_KEY`, `BTRFS_REMAP_KEY`, and `BTRFS_REMAP_BACKREF_KEY` items, plus block-group `remap_bytes` and `identity_remap_count`.

## Control Flow

`btrfs_relocate_block_group()` is the main entry point. It waits for unfinished root drops, looks up the block group and extent root, starts cancellable relocation, marks the block group read-only, deletes v1 space-cache data that could block relocation, optionally creates a data relocation inode, waits for block-group reservations and ordered writers, finishes zoned allocation state, then chooses a relocation strategy.

In legacy relocation, `do_nonremap_reloc()` loops over `relocate_block_group()`. The first stage, `MOVE_DATA_EXTENTS`, scans extent items, relocates data into the data relocation inode using clustered preallocation and dirty writeback, and relocates tree blocks by building backref trees. After relocated data writeback finishes, the stage switches to `UPDATE_DATA_PTRS`, where file extent items are rewritten to point at the new data locations and extent refs are adjusted.

Tree relocation scans the extent tree with `find_next_extent()`. Tree extents are queued by `add_tree_block()` or discovered from data backrefs by `add_data_references()`. `relocate_tree_blocks()` reads first keys, builds a backref tree with `build_backref_tree()`, reserves metadata, selects or creates relocation roots, and uses `do_relocation()`/`btrfs_reloc_cow_block()` to COW or relink blocks. After scanning, `prepare_to_merge()` marks relocation roots for merge, `merge_reloc_roots()` calls `merge_reloc_root()` to swap compatible subtrees back into their filesystem roots, and `clean_dirty_subvols()` drops merged or orphaned relocation trees.

Relocation-root lifecycle is transaction-driven. `btrfs_init_reloc_root()` creates a special `BTRFS_TREE_RELOC_OBJECTID` snapshot for shareable roots while relocation is active. `btrfs_update_reloc_root()` updates the on-disk root item and marks dead relocation trees during merge. `find_reloc_root()` resolves root bytenr lookups through `reloc_control::reloc_root_tree`.

Crash recovery flows through `btrfs_recover_relocation()`. It scans root-tree relocation-root items, marks garbage roots when the corresponding filesystem root is missing, rebuilds `reloc_control`, relinks live relocation roots to filesystem roots, commits that state, resumes merge, cleans dirty subvolumes, and finally cleans the data relocation tree orphan inode when legacy relocation is in use.

Remap-tree relocation is selected by `should_relocate_using_remap_tree()`. Existing remaps targeting the source block group are first moved away by `move_existing_remaps()`. `start_block_group_remapping()` creates identity remap entries from free-space-tree state, marks the chunk and block group remapped, removes source free-space records, and drops free-space cache. `do_remap_reloc()` repeatedly reserves replacement logical ranges, copies data through direct remap I/O, replaces identity remap ranges with remap/backref items, updates free-space tree state, and marks the block group fully remapped when all identity entries are gone.

## Dependencies

This file includes Btrfs headers for ctree access, disk I/O, transactions, volumes/chunk maps, tree locking, inodes, async/free-space/qgroup/delalloc/block-group/backref/subpage/zoned/space-info/extent-tree/root-tree/file-item/super/tree-checker/raid-stripe/free-space-tree support, plus Linux scheduler, page cache, writeback, block device, rb-tree, slab, and error-injection facilities.

Internally it depends on transaction handles, delayed refs, block reservations, extent buffers, path search, backref cache/walk APIs, extent I/O trees, ordered extents, qgroup swapped-block tracing, free-space-tree mutation, block-group accounting, chunk map/device updates, and relocation cancellation flags.

## Integration Points

- Balance/shrink/conversion code calls `btrfs_relocate_block_group()`.
- Transaction code records roots and calls relocation-root init/update hooks as roots are dirtied.
- Tree COW calls `btrfs_reloc_cow_block()`, which updates backref-cache nodes and rewrites file extents during `UPDATE_DATA_PTRS`.
- Ordered extent completion calls `btrfs_reloc_clone_csums()` so relocated data retains original checksums.
- Snapshot creation calls pre/post hooks to reserve merge metadata and create relocation roots for new snapshots.
- Root-tree code persists relocation-root items through `btrfs_insert_root()` and `btrfs_update_root()`.
- Free-space-tree, chunk-map, and device extent code integrate with remap-tree relocation and final stripe removal.
- Mount recovery calls `btrfs_recover_relocation()` before normal operation resumes.

## Risks

- Relocation mixes long-running scans, transactions, writeback, COW, and root swapping. Incorrect stage transitions can leave data moved but file extents still pointing at the source block group.
- Backref tree correctness is critical. Missing or mismatched roots are treated as corruption (`-EUCLEAN`) because relocation can otherwise update the wrong tree.
- Relocation-root references are deliberately held from both `root->reloc_root` and relocation lists. Incorrect list/ref handling can leak roots or drop a root still visible to transaction code.
- Memory barriers around `BTRFS_ROOT_DEAD_RELOC_TREE` and `root->reloc_root` protect concurrent readers. Reordering those updates can expose freed relocation roots.
- Metadata reservation uses retries and `-EAGAIN` to avoid ENOSPC while inside a transaction. Bypassing reservation helpers risks unexpected ENOSPC after tree modifications begin.
- Data relocation must preserve extent boundaries and owner attribution, especially with subpage folios, RAID stripe tree behavior, simple quotas, and checksum cloning.
- Remap-tree relocation updates remap items, backrefs, free-space-tree state, block-group counters, chunk flags, and copied data together. Partial failure must abort or commit transaction state consistently.
- Cancellation is explicit through balance/reloc cancel requests and fatal signals; callers must still run merge/cleanup paths after cancellation.

## Test/Build Signals

- Build coverage should include both remap-tree and non-remap-tree configurations because `btrfs_relocate_block_group()` has two major strategies.
- Legacy relocation tests should cover tree-only block groups, data block groups, shared subvolume trees, relocation-root merge, snapshot creation during merge, cancellation, ENOSPC retry, and crash recovery with relocation roots left in the root tree.
- Remap-tree tests should cover identity remap creation from free-space extents and bitmaps, short replacement allocations, moving existing remaps, direct copy I/O errors, translation truncation, range removal, and final identity-remap removal.
- Fault injection around `btrfs_should_cancel_balance()`, transaction start/commit, metadata reservation, path allocation, remap item insertion, and copy I/O should verify cleanup invariants.
- Runtime signals include warnings for nonzero block-group `pinned`, `reserved`, or `used` after legacy relocation, assertions around pending backref nodes, remap byte counters reaching zero, and recovery successfully cleaning data relocation orphan inodes.
