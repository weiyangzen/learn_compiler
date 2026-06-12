# Research: sources/linux/fs/btrfs/root-tree.c

## Purpose

`root-tree.c` implements root-tree item access, update, deletion, root reference maintenance, orphan-root discovery, old-format root item repair, root timestamp updates, and metadata reservation for subvolume operations. Its job is to keep the root tree's persistent records coherent across normal subvolume operations, snapshots, deletion recovery, and relocation.

## Important APIs and Data Structures

- `btrfs_read_root_item()` reads a root item from an extent buffer and zero-initializes fields added after older on-disk formats; it also regenerates the UUID when the new fields are considered invalid.
- `btrfs_find_root()` searches a root tree path for a `BTRFS_ROOT_ITEM_KEY`, supporting exact lookup or highest-offset lookup when `search_key->offset == -1ULL`.
- `btrfs_set_root_node()` writes root bytenr, level, and generation from an extent buffer into a `btrfs_root_item`.
- `btrfs_update_root()` searches for an existing root item, enlarges old short items when necessary, updates `generation_v2`, and writes the full root item back.
- `btrfs_insert_root()` sets `generation_v2` and inserts a new full-size root item.
- `btrfs_find_orphan_roots()` scans `BTRFS_ORPHAN_ITEM_KEY` entries and either removes stale orphan items or queues roots that need deletion.
- `btrfs_del_root()`, `btrfs_add_root_ref()`, and `btrfs_del_root_ref()` manipulate root items and paired root ref/backref items.
- `btrfs_check_and_init_root_item()` uses `BTRFS_INODE_ROOT_ITEM_INIT` to lazily initialize root flags and byte limit for old subvolumes.
- `btrfs_update_root_times()` records the current real time and transaction id into the root item under `root_item_lock`.
- `btrfs_subvolume_reserve_metadata()` reserves qgroup metadata and block reserve bytes for subvolume/snapshot operations.

## Control Flow

Root lookup begins with `btrfs_find_root()`, which calls `btrfs_search_slot()`, handles exact versus highest-offset searches, verifies that the found key has the requested objectid and `BTRFS_ROOT_ITEM_KEY` type, reads the root item if requested, copies the resolved key if requested, and releases the path before returning.

Root updates use `btrfs_update_root()`. After finding the item, it checks whether the existing item is shorter than the current `struct btrfs_root_item`. If so, it deletes and reinserts the item at the full size before writing the new contents. It always synchronizes `generation_v2` to the root generation before the final write.

Orphan discovery loops over root-tree orphan items. For each orphan id, it tries to load the filesystem root. Missing roots lead to transaction-joined deletion of the orphan item. Existing roots with zero refs are marked dead; if `drop_progress` is nonzero, filesystem/root unfinished-drop flags are set so balance/relocation waits for cleanup.

Root ref creation and deletion are two-step operations. `btrfs_add_root_ref()` inserts the backref item first, then switches the key to the forward ref and inserts the matching item. `btrfs_del_root_ref()` deletes the backref after validating dirid/name, returns its sequence, then deletes the forward ref.

Subvolume metadata reservation first reserves qgroup prealloc bytes when qgroups are enabled, then reserves calculated metadata bytes in the supplied block reservation, optionally migrating from the global reservation on `-ENOSPC`.

## Dependencies

This file includes Btrfs core headers for ctree/key operations, filesystem state, transactions, disk I/O/root reads, qgroups, space-info/block reservations, accessors, root-tree declarations, orphan handling, and messages. It depends on path allocation/search helpers, extent-buffer item access, root item accessors, delayed transaction abort handling, qgroup reservation/freeing, and orphan/dead-root queues.

## Integration Points

- Relocation creates and updates relocation roots through `btrfs_insert_root()` and `btrfs_update_root()`.
- Snapshot/subvolume operations rely on root refs, root item insertion/update, timestamps, and special metadata reservations.
- Mount-time cleanup calls `btrfs_find_orphan_roots()` to resume deletion of roots that had orphan items.
- Transaction commit paths rely on `generation_v2` being kept in sync so future mounts can distinguish valid new-format fields.
- Qgroup code integrates through metadata preallocation in `btrfs_subvolume_reserve_metadata()`.

## Risks

- `btrfs_update_root()` aborts the transaction on missing root keys or failed item rewrite after changes; callers must propagate errors.
- Old root-item compatibility depends on item size and generation/generation_v2 checks. Direct readers that skip `btrfs_read_root_item()` may observe uninitialized fields.
- `btrfs_find_orphan_roots()` can join transactions while scanning to remove stale orphan items; failures here block safe recovery cleanup.
- Root ref/backref operations are paired but not wrapped in a local rollback path; an insertion failure aborts the transaction because a single-sided ref would corrupt namespace relationships.
- `btrfs_subvolume_reserve_metadata()` must release qgroup prealloc bytes on reservation failure; changes to reservation sizing can leak qgroup accounting if this coupling is broken.

## Test/Build Signals

- Build failures usually indicate missing concrete Btrfs definitions for accessors, path helpers, qgroup functions, or orphan APIs.
- Useful runtime coverage includes old-format root item reads, update of short root items, exact and highest-offset root lookup, insertion/deletion of root items, paired root ref/backref insert/delete, stale orphan item deletion, unfinished-drop detection, and qgroup reservation failure paths.
- Transaction abort paths should be exercised with fault injection around item deletion/insertion and root ref insertion.
