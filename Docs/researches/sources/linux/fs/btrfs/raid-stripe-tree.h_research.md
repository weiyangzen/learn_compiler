# Research: sources/linux/fs/btrfs/raid-stripe-tree.h

## Purpose
This header declares the RAID stripe tree interface and small helpers. It defines which data block-group profiles require stripe tree updates and exposes insertion, deletion, and lookup operations.

## Important APIs/Data Structures
- `BTRFS_RST_SUPP_BLOCK_GROUP_MASK` lists supported stripe-tree profiles: DUP, RAID1 variants, RAID0, and RAID10.
- `btrfs_delete_raid_extent()` removes a logical range from the stripe tree.
- `btrfs_get_raid_extent_offset()` resolves a logical range and stripe selection to a physical offset in a `btrfs_io_stripe`.
- `btrfs_insert_raid_extent()` records stripe extents attached to an ordered extent.
- `btrfs_insert_one_raid_extent()` is exported for sanity tests when enabled.
- `btrfs_need_stripe_tree_update()` checks the RAID stripe tree incompat bit, requires data block groups, and accepts only supported profiles.
- `btrfs_num_raid_stripes()` derives stride count from an item size.

## Control Flow
Callers use `btrfs_need_stripe_tree_update()` before deciding whether a data mapping operation should create or delete stripe tree items. Write completion paths call insertion with an ordered extent. Extent removal paths call deletion with a logical start and length. Read mapping paths call lookup with logical address, length, map type, stripe index, and target stripe object.

## Dependencies
The header includes Linux types, Btrfs tree UAPI definitions, filesystem incompat helpers from `fs.h`, and on-disk accessors. It forward-declares the Btrfs I/O, filesystem, ordered extent, and transaction structures used by the public functions.

## Integration Points
- Implemented by `raid-stripe-tree.c`.
- Used by volume/chunk mapping code to decide whether the RAID stripe tree is needed for a data profile.
- Used by ordered extent completion to persist stripe mappings.
- Used by lookup paths that need precise per-stripe physical offsets.
- Used by print-tree diagnostics through the shared `btrfs_num_raid_stripes()` item-size helper.

## Risks
- `btrfs_num_raid_stripes()` assumes item sizes are valid multiples of `struct btrfs_raid_stride`; callers should only use it on validated stripe extent items.
- The profile mask intentionally excludes unsupported block-group profiles; expanding stripe tree support requires updating this mask and the implementation.
- `btrfs_need_stripe_tree_update()` returns false unless the incompat bit is set, so callers must not assume stripe records exist on older filesystems.
- Lookup callers must pass a correct `map_type` and `stripe_index`, especially for DUP profiles.

## Test/Build Signals
- Compile-time signals include successful inclusion by implementation, diagnostics, and mapping code without circular type requirements.
- Functional tests should exercise the helper against metadata/system block groups, unsupported profiles, supported data profiles, and filesystems without the RAID stripe tree incompat bit.
- Sanity-test builds expose `btrfs_insert_one_raid_extent()` and can validate item stride-count calculations.
