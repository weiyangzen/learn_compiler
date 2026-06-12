# Research: sources/linux/fs/btrfs/root-tree.h

## Purpose

`root-tree.h` declares the public helpers for manipulating Btrfs root-tree items, root references, orphan roots, root item initialization, root timestamps, and metadata reservation for subvolume operations. It is the external contract for the functions implemented in `root-tree.c`.

## Important APIs and Data Structures

- `btrfs_find_root()` searches the root tree for a `BTRFS_ROOT_ITEM_KEY`, optionally returning the root item and resolved key.
- `btrfs_insert_root()`, `btrfs_update_root()`, and `btrfs_del_root()` create, update, and delete root items.
- `btrfs_add_root_ref()` and `btrfs_del_root_ref()` maintain paired forward/back root-reference items for subvolume and snapshot directory entries.
- `btrfs_find_orphan_roots()` scans root-tree orphan items and queues roots that still need deletion.
- `btrfs_set_root_node()` copies an extent buffer's bytenr, level, and generation into a root item.
- `btrfs_check_and_init_root_item()` repairs old root items that lack initialized flag/limit fields.
- `btrfs_update_root_times()` updates root creation/change transaction and ctime fields.
- `btrfs_subvolume_reserve_metadata()` reserves metadata and qgroup space for subvolume or snapshot operations.

The header forward-declares `fscrypt_str`, extent buffers, keys, roots, root items, paths, filesystem info, block reservations, and transaction handles.

## Control Flow

Root creation uses `btrfs_insert_root()` after the caller has prepared a key and root item. Later metadata changes call `btrfs_set_root_node()` and `btrfs_update_root()` to persist a new root node location or generation. Lookup users allocate a path and call `btrfs_find_root()`, which supports exact keys and highest-offset lookup through an offset of `-1ULL`.

Subvolume visibility is represented by paired root ref/backref items: `btrfs_add_root_ref()` inserts both directions, while `btrfs_del_root_ref()` validates the directory id and name, returns the stored sequence, and deletes both directions.

Mount or recovery paths call `btrfs_find_orphan_roots()` to process root orphan items. Subvolume operations call `btrfs_subvolume_reserve_metadata()` before performing tree/root-tree updates.

## Dependencies

The header includes only `<linux/types.h>` and relies on callers including concrete Btrfs definitions where needed. The declarations in this header are implemented in `root-tree.c`, which depends on root-tree item accessors, transaction APIs, qgroup reservations, orphan handling, path/search helpers, and block reservation accounting.

## Integration Points

- Relocation code uses root insertion/update helpers for relocation-root items.
- Snapshot and subvolume creation/deletion use root-item CRUD, root refs, timestamp updates, and metadata reservation.
- Mount recovery uses orphan-root discovery to resume dropped snapshots or remove stale orphan items.
- Transaction code depends on `btrfs_update_root()` and `btrfs_insert_root()` preserving `generation_v2` consistency in persisted root items.
- Qgroup accounting integrates through `btrfs_subvolume_reserve_metadata()`.

## Risks

- `btrfs_find_root()` releases the supplied path before returning, so callers must not expect a live positioned path.
- Root ref deletion validates name and directory metadata before deleting; mismatches return `-ENOENT` and must not be treated as a partial deletion.
- Root item size compatibility is handled in `root-tree.c`; callers should avoid bypassing these helpers when reading or writing root items.
- Metadata reservation for subvolume operations has different qgroup sizing from ordinary file updates; using generic transaction reservation can under-reserve.

## Test/Build Signals

- Build coverage should include all root-tree consumers because this header intentionally forward-declares most types.
- Root-tree tests should cover exact and highest-offset lookup, insertion/update/delete, old root-item upgrade, root ref/backref pair creation and deletion, orphan root scanning, and metadata reservation fallback to the global reserve.
- Recovery-oriented tests should verify that orphan roots with nonzero drop progress set unfinished-drop state and are queued for cleanup.
