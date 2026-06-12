# Research: sources/linux/fs/btrfs/raid-stripe-tree.c

## Purpose
This file implements the RAID stripe tree runtime operations. It records and updates `BTRFS_RAID_STRIPE_KEY` items that map logical data ranges to per-stripe device ids and physical offsets, deletes or splits those items when extents are removed, and resolves logical reads back to physical stripe offsets.

## Important APIs/Data Structures
- `btrfs_delete_raid_extent()` removes a logical range from the stripe tree, including partial deletion and hole punching inside an existing stripe extent.
- `btrfs_insert_one_raid_extent()` builds one stripe extent item from a `btrfs_io_context` and inserts or updates it in the stripe root.
- `btrfs_insert_raid_extent()` inserts all stripe extents accumulated on an ordered extent and releases their `btrfs_io_context` references.
- `btrfs_get_raid_extent_offset()` looks up the stripe extent covering a logical range and fills the selected `btrfs_io_stripe` physical address, shortening the length if the lookup crosses a stripe-extent boundary.
- `btrfs_partially_delete_raid_extent()` rewrites one existing item as a shorter shifted extent.
- `update_raid_extent_item()` overwrites an existing item payload after an insert collision.
- On-disk payloads are `struct btrfs_stripe_extent` with flexible `struct btrfs_raid_stride` entries.

## Control Flow
Deletion first checks whether the RAID stripe tree incompat bit and stripe root are present. Outside tests, it also maps the logical range to verify that the block-group profile needs stripe tree updates. It searches the stripe tree by logical start, backs up to the covering or preceding item, then handles four cases: range punches a middle hole, range trims the right side of an item, range trims the left side, or range covers the whole item. Partial cases delete/reinsert or duplicate/update items so key objectid/offset continue to describe logical start and length, while stride physical offsets are adjusted by the removed front padding.

Insertion converts each `btrfs_io_context` stripe into a `btrfs_stripe_extent` item. The key objectid is `bioc->logical`, the type is `BTRFS_RAID_STRIPE_KEY`, and the offset is `bioc->size`. If insertion finds an existing key, the payload is updated in place; other errors abort the transaction.

Ordered-extent insertion loops over `ordered_extent->bioc_list`, inserts each recorded stripe extent, and then removes and drops all bioc references.

Lookup starts at the requested logical address, backs up one slot if exact search misses, and walks forward until it finds a stripe extent containing the logical byte. It computes the offset into that extent, trims `*length` if the requested range crosses the extent end, scans the stride array for the requested device id, applies duplicate-profile stripe-index filtering, and returns the resolved physical address.

## Dependencies
The file depends on Btrfs tree UAPI constants, ctree/path operations, filesystem incompat flags, accessors, transaction helpers, disk I/O, volume mapping, ordered extent I/O contexts, and diagnostic printing declarations. It also uses test export macros for sanity-test visibility.

## Integration Points
- Write completion/ordered extent code provides `bioc_list` entries that become persisted stripe tree records.
- Extent deletion/truncate/free paths call deletion to keep the stripe tree aligned with logical extent lifetime.
- Read mapping code calls lookup when stripe tree data is needed to resolve logical ranges to the correct physical device offset.
- `btrfs_need_stripe_tree_update()` from the header determines whether a block-group profile participates.
- Sanity tests can call `btrfs_insert_one_raid_extent()` when `CONFIG_BTRFS_FS_RUN_SANITY_TESTS` is enabled.

## Risks
- Deletion has several boundary cases around slots, previous items, and ranges that span multiple stripe extents; off-by-one errors can leave stale mappings or delete too much.
- Partial rewrites must adjust all stride physical offsets consistently with the logical front padding.
- `btrfs_duplicate_item()` can split leaves, so callers must refresh leaf pointers after duplication.
- Lookup must trim lengths at stripe-extent boundaries or higher layers may build I/O that assumes physical contiguity where none exists.
- Duplicate profiles need stripe-index filtering in addition to device-id matching.
- Insert collision handling updates payloads but treats unexpected search results as errors and may abort the transaction.

## Test/Build Signals
- Build signals include accessor consistency for `btrfs_stripe_extent`/`btrfs_raid_stride`, transaction/path APIs, and ordered extent `bioc_list` fields.
- Sanity coverage should include single insert, duplicate-key update, deletion of whole items, front trim, tail trim, middle hole punch, multi-item deletion, and lookup across boundaries.
- Runtime signals include tracepoints for insertion, deletion, and lookup, debug messages when lookup cannot find a stripe, and transaction aborts on insertion/update failures.
- Profile gating should be tested with unsupported profiles and with the RAID stripe tree incompat bit disabled.
