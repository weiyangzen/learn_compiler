# Research: sources/linux/fs/btrfs/orphan.c

## Purpose
This file provides minimal helpers for inserting and deleting Btrfs orphan items. Orphan items are btree records keyed by `BTRFS_ORPHAN_OBJECTID`, `BTRFS_ORPHAN_ITEM_KEY`, and an object/root-specific offset, allowing orphan cleanup logic elsewhere to find work that must be completed after crashes or delayed deletion.

## Important APIs/Data Structures
- `btrfs_insert_orphan_item(struct btrfs_trans_handle *trans, struct btrfs_root *root, u64 offset)` inserts an empty orphan item.
- `btrfs_del_orphan_item(struct btrfs_trans_handle *trans, struct btrfs_root *root, u64 offset)` searches for and deletes an orphan item.
- Both functions build a `struct btrfs_key` with fixed objectid/type and caller-provided offset.
- Both use `BTRFS_PATH_AUTO_FREE(path)` so allocated paths are released automatically on return.

## Control Flow
Insertion allocates a path, builds the orphan key, and calls `btrfs_insert_empty_item()` with item size zero in the caller's transaction. Deletion allocates a path, builds the same key, searches the target root with write intent through `btrfs_search_slot()`, returns search errors directly, returns `-ENOENT` if the item is absent, and otherwise deletes the item with `btrfs_del_item()`.

## Dependencies
The file depends on `ctree.h` for keys, paths, and btree item operations, and on `orphan.h` for its public declarations. It assumes the caller supplies a valid transaction and root and has already handled higher-level orphan semantics.

## Integration Points
- Orphan cleanup, unlink, truncate, subvolume deletion, or transaction recovery code can use these helpers to maintain orphan records.
- The key format integrates with Btrfs tree search and item deletion primitives.
- Transaction ownership remains with the caller; these helpers only add or delete a single zero-sized item.

## Risks
- Duplicate inserts depend on `btrfs_insert_empty_item()` returning an existing-item error; callers must decide whether that is acceptable.
- Deletion returns `-ENOENT` for absent records, which callers must handle deliberately during cleanup races.
- The helpers do not reserve transaction items or metadata; callers must reserve enough space before calling.
- Incorrect offset selection by callers can orphan the wrong object or fail to remove a needed cleanup record.

## Test/Build Signals
- Build success verifies the small API matches `orphan.h`.
- Functional tests should insert and delete orphan records in a transaction, delete missing records, and exercise crash/recovery paths that depend on orphan items.
- Error-path tests should cover path allocation failure and btree search/insert/delete failures.
