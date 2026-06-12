# Research: sources/linux/fs/btrfs/inode-item.c

## Purpose

`inode-item.c` implements Btrfs inode metadata item helpers: finding, inserting, and deleting inode back references; inserting empty inode items; looking up inode/root items; and truncating inode-associated tree items. It bridges directory/reference metadata with extent item removal and transaction/delayed-ref updates during truncate.

## Important APIs/Data Structures

- Backref search helpers: `btrfs_find_name_in_backref()` scans `BTRFS_INODE_REF_KEY` item payloads, while `btrfs_find_name_in_ext_backref()` scans `BTRFS_INODE_EXTREF_KEY` payloads and matches parent objectid plus name.
- Extended ref lookup: `btrfs_lookup_inode_extref()` hashes parent/name with `btrfs_extref_hash()` and searches for the extref item.
- Ref deletion: `btrfs_del_inode_ref()` removes regular refs and falls back to `btrfs_del_inode_extref()` if needed.
- Ref insertion: `btrfs_insert_inode_ref()` inserts or extends a regular ref item and falls back to `btrfs_insert_inode_extref()` on `-EMLINK` when the extended inode ref feature is enabled.
- Inode item primitives: `btrfs_insert_empty_inode()` inserts an empty `BTRFS_INODE_ITEM_KEY`, and `btrfs_lookup_inode()` searches for an inode/root item with special handling for root item lookup at offset `-1`.
- Truncation: `btrfs_truncate_inode_items()` removes or shrinks inode items according to `struct btrfs_truncate_control`.
- Trace helper: `btrfs_trace_truncate()` emits inline or regular file extent trace events when an inode pointer is available.

## Control Flow

Regular inode ref insertion builds a key `(inode_objectid, BTRFS_INODE_REF_KEY, ref_objectid)` and attempts `btrfs_insert_empty_item()`. If the item already exists, it scans for duplicate names, extends the item, and appends a new `struct btrfs_inode_ref`. If insertion fails with `-EOVERFLOW`, it maps duplicate-name cases to `-EEXIST` and otherwise treats the item as link-saturated with `-EMLINK`. When `-EMLINK` occurs and `EXTENDED_IREF` is enabled, it inserts into an extref item keyed by `btrfs_extref_hash(parent, name)`.

Deletion mirrors insertion. `btrfs_del_inode_ref()` searches the regular ref item, finds the named ref inside the item payload, optionally returns its index, and either deletes the whole item or memmoves later refs down and truncates the item. If the regular item or name is missing, it calls `btrfs_del_inode_extref()`, which performs the same operation on an extended ref item and aborts the transaction if the expected extref item exists but the matching name cannot be found.

`btrfs_lookup_inode()` is a thin search wrapper. For root item lookups using offset `-1`, if the exact search misses but the previous slot has the same objectid and type, it rewinds the path slot and returns success.

`btrfs_truncate_inode_items()` starts from the highest key for `control->ino` and walks backward. It stops when the objectid changes or the key type is lower than `control->min_type`. Items with type greater than `min_type` are deleted. For file extents, it calculates item end, decides whether to delete or shrink based on `new_size`, updates `control->extents_found`, `sub_bytes`, and `last_size`, optionally clears the inode's file extent range, and drops delayed refs for deleted disk extents unless `skip_ref_updates` is set. It batches adjacent deletions with `pending_del_nr`/`pending_del_slot`, releases and reacquires paths when needed, and may return `-EAGAIN` to let higher layers refill reservations or end long shareable-root transactions.

Inline extents get special handling. Plain unencoded inline data can be truncated in place by updating ram bytes and truncating the item. Encoded inline extents that overlap the new size cannot be partially truncated, so the function returns `BTRFS_NEED_TRUNCATE_BLOCK`.

## Dependencies

The file includes `ctree.h`, `fs.h`, `messages.h`, `inode-item.h`, `disk-io.h`, `transaction.h`, `space-info.h`, `accessors.h`, `extent-tree.h`, and `file-item.h`. It relies on ctree path/item mutation helpers, extent-buffer read/write/memmove operations, inode/file extent accessors, transaction abort and delayed ref APIs, extent freeing, delayed refs reservation refill, and tracepoints.

It depends on `inode-item.h` for `struct btrfs_truncate_control`, `BTRFS_NEED_TRUNCATE_BLOCK`, flag helpers, and extref hash logic. It also uses `fs.h` data from `root->fs_info`, especially sector size for truncation alignment.

## Integration Points

- Directory/link operations use inode ref insert/delete helpers to maintain backrefs from inode to parent directory/name/index.
- Free-space cache inode creation calls `btrfs_insert_empty_inode()` from `free-space-cache.c`.
- Free-space cache truncation uses `btrfs_truncate_inode_items()` with a control struct targeting all data extents of the cache inode.
- Normal file truncate, inode eviction, orphan cleanup, and snapshot/drop logic use `btrfs_truncate_inode_items()` to remove file extents and other inode items.
- Extent reference accounting integrates through `btrfs_free_extent()` and `btrfs_init_data_ref()` when file extent items are deleted.
- Tracepoints receive truncation details through `btrfs_trace_truncate()`.

## Risks

- Inode ref items are packed variable-length arrays. Incorrect name length, memmove length, or item truncation can corrupt multiple refs in one item.
- Extended inode refs depend on CRC32C hash collisions being handled by scanning all extrefs in the item; callers must not assume one item equals one ref.
- `btrfs_insert_inode_ref()` only falls back to extrefs if the incompat feature is already set. Without it, saturated regular refs return `-EMLINK`.
- Truncation mixes item deletion, in-place extent shrinking, delayed ref creation, extent range clearing, and reservation refill. Error handling must abort transactions on metadata or extent accounting failures.
- Shareable roots use "be nice" behavior to avoid holding transactions too long; callers must handle `-EAGAIN`.
- Encoded inline extents can force `BTRFS_NEED_TRUNCATE_BLOCK`, so callers need a second-stage truncate-block path.
- The function assumes `new_size == 0` unless truncating data extents, enforced by assertions.

## Test/Build Signals

- Build coverage requires the extended inode ref feature constants, fscrypt string type, extent buffer accessors, tracepoints, and file extent accessors.
- Runtime signals include `-EEXIST` for duplicate refs, `-EMLINK` for regular ref item overflow without extref fallback, `-ENOENT` for missing refs, `BTRFS_NEED_TRUNCATE_BLOCK` for partially truncated encoded inline extents, and `-EAGAIN` for reservation/transaction pacing.
- Transaction aborts on impossible extref lookup failures or extent-freeing errors are important corruption signals.
- Truncate correctness can be observed through updated `control->sub_bytes`, `control->last_size`, `control->extents_found`, removed items, and delayed ref updates.
