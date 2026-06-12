# Research: sources/linux/fs/btrfs/uuid-tree.c

## Purpose

`uuid-tree.c` implements the Btrfs UUID tree, an index from subvolume UUIDs and received UUIDs to subvolume root IDs. It supports adding and removing UUID references, checking item capacity, validating existing UUID tree entries, creating the UUID tree, and scanning existing roots to populate or repair the index.

The UUID tree lets Btrfs find subvolumes by UUID-related identifiers without scanning all root items every time.

## Important APIs and Data Structures

- `btrfs_uuid_to_key()` converts a 16-byte UUID and UUID key type into a `struct btrfs_key`; the first and second little-endian `u64` halves become `objectid` and `offset`.
- `btrfs_uuid_tree_add()` adds a subvolume ID to a UUID/type item, creating or extending the item as needed.
- `btrfs_uuid_tree_remove()` removes one subvolume ID from a UUID/type item, deleting the item if it becomes empty or compacting/truncating it otherwise.
- `btrfs_uuid_tree_check_overflow()` checks whether another `u64` subvolume ID can fit in the UUID item within the leaf size.
- `btrfs_uuid_tree_iterate()` walks existing UUID tree entries, validates them against live roots, and removes stale entries.
- `btrfs_uuid_scan_kthread()` scans the tree root for root items and adds non-empty subvolume UUIDs and received UUIDs to the UUID tree.
- `btrfs_create_uuid_tree()` creates the UUID tree root and starts the rescan thread.

UUID tree item payloads are arrays of little-endian `u64` subvolume IDs. Supported item types in this file are `BTRFS_UUID_KEY_SUBVOL` and `BTRFS_UUID_KEY_RECEIVED_SUBVOL`.

## Control Flow

Add starts with `btrfs_uuid_tree_lookup()` to avoid duplicates. If the UUID/subid pair already exists or an error occurs, that result is returned. Otherwise, `btrfs_uuid_tree_add()` inserts an empty item of one `u64` payload. If the UUID key already exists, it extends the item and writes the new subid at the end.

Remove searches the UUID root with transaction intent. It validates that the item size is a multiple of `u64`, scans for the requested subid, and returns `-ENOENT` if absent. If the payload has only one subid, it deletes the whole item; otherwise it memmoves bytes after the removed subid over the gap and truncates the item by one `u64`.

Overflow checking searches for the UUID item. Missing items are safe. Existing items are checked as `sizeof(struct btrfs_item) + item_size + sizeof(u64) > BTRFS_LEAF_DATA_SIZE(fs_info)`.

Iteration starts from key zero and uses `btrfs_search_forward()`, then walks items with `btrfs_next_item()`. For recognized UUID key types, it reconstructs the UUID from the key halves, scans each subid payload, and calls `btrfs_check_uuid_tree_entry()`. Stale entries are removed in a small transaction through `btrfs_uuid_iter_rem()`, then the search restarts.

The scan kthread walks root items from `fs_info->tree_root`. For live subvolume roots with non-empty `uuid` or `received_uuid`, it starts a two-item transaction against `fs_info->uuid_root`, adds the corresponding UUID tree entries, ends the transaction, and advances the search key. On successful non-closing completion it sets `BTRFS_FS_UPDATE_UUID_TREE_GEN`.

Creation starts a tree-root transaction, creates `BTRFS_UUID_TREE_OBJECTID`, commits the transaction, then takes `uuid_tree_rescan_sem` and starts `btrfs_uuid_scan_kthread()`.

## Dependencies

The file includes kernel kthread, UUID, and unaligned-access headers plus Btrfs headers `messages.h`, `ctree.h`, `transaction.h`, `disk-io.h`, `fs.h`, `accessors.h`, `uuid-tree.h`, and `ioctl.h`. It depends on Btrfs path allocation, search/insert/extend/delete/truncate item helpers, extent-buffer read/write/memmove helpers, root lookup and release, transaction start/end/commit/abort, tree creation, filesystem closing checks, semaphores, and rescheduling.

## Integration Points

- Subvolume creation, receive, deletion, and UUID update paths use add/remove/check helpers to keep the UUID index synchronized.
- Mount or feature-upgrade paths can call `btrfs_create_uuid_tree()` to create the tree and launch the population scan.
- Scrub/cleanup style maintenance can use `btrfs_uuid_tree_iterate()` to remove stale UUID entries that no longer match existing subvolume roots.
- The scan thread interacts with `fs_info->uuid_root`, `fs_info->tree_root`, `uuid_tree_rescan_sem`, `BTRFS_FS_UPDATE_UUID_TREE_GEN`, and filesystem closing state.
- `btrfs_check_uuid_tree_entry()` integrates with `btrfs_get_fs_root()` and root item UUID fields to validate index entries.

## Risks

- UUID item payload size must stay aligned to `sizeof(u64)`. The code warns and treats malformed items as absent or skipped.
- Add uses lookup-before-insert and then handles `-EEXIST`; callers still need proper transaction serialization around UUID updates.
- Item extension can exceed leaf capacity unless callers check overflow before adding in paths where this matters.
- Iteration removes stale entries and restarts the search, which is correct but sensitive to key advancement after `-ENOENT` races.
- The scan thread must end any open transaction and release `uuid_tree_rescan_sem` on all exits.
- Closing filesystems interrupt scans; callers must distinguish clean completion from `-EINTR`/closing behavior.

## Test/Build Signals

- Build coverage should include UUID tree feature code, kthread support, and normal transaction/item helper configurations.
- Functional tests should add duplicate UUID/subid pairs, append multiple subids under one UUID key, remove first/middle/last subids, delete the final subid, and reject malformed item sizes.
- Overflow tests should fill a UUID item near leaf capacity and expect `-EOVERFLOW`.
- Scan tests should create subvolumes with normal and received UUIDs, run the scan thread, and verify the UUID tree contains both key types.
- Cleanup tests should mutate or delete roots and confirm `btrfs_uuid_tree_iterate()` removes stale entries while preserving valid ones.
- Runtime signals include `uuid item with illegal size` warnings, `uuid_tree_add failed` warnings, kthread failure warnings, and `BTRFS_FS_UPDATE_UUID_TREE_GEN` being set after successful scan completion.
