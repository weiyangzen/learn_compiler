# Research: sources/linux/fs/btrfs/uuid-tree.h

## Purpose

`uuid-tree.h` declares the public Btrfs UUID tree helpers. The UUID tree maps UUID key types to subvolume IDs and is maintained through transaction-aware add/remove operations, overflow checks, tree creation, and a background scan.

## Important APIs and Data Structures

- `btrfs_uuid_tree_add()` adds a UUID/type/subvolume-ID mapping inside an existing transaction.
- `btrfs_uuid_tree_remove()` removes one UUID/type/subvolume-ID mapping inside an existing transaction.
- `btrfs_uuid_tree_check_overflow()` checks whether adding another subvolume ID to a UUID item can fit in the leaf.
- `btrfs_uuid_tree_iterate()` validates UUID tree entries and removes stale ones.
- `btrfs_create_uuid_tree()` creates the UUID tree and starts population scanning.
- `btrfs_uuid_scan_kthread()` is the background scanner entry point.

The header forward-declares `struct btrfs_trans_handle` and `struct btrfs_fs_info` and includes `<linux/types.h>` for `u8` and `u64`.

## Control Flow

Mutation callers operate inside a transaction: they call add or remove with the UUID bytes, item type, and subvolume ID. Callers that may append to an existing UUID item can call the overflow check before add. Filesystem setup can create the tree, which then launches the kthread scanner. Maintenance code can call iterate to validate and prune existing entries.

## Dependencies

The API depends on Btrfs transaction handles and filesystem state. Concrete behavior relies on Btrfs btree item manipulation, root lookup, and kthread infrastructure implemented in `uuid-tree.c`.

## Integration Points

- Subvolume/root lifecycle code includes this header to update UUID indexes.
- Mount or feature initialization includes it to create/populate the UUID tree.
- Cleanup paths include it to iterate and repair stale UUID mappings.
- The scanner entry point is suitable for `kthread_run()` and receives `fs_info` as its data pointer.

## Risks

- Add/remove require a valid `fs_info->uuid_root`; callers must not invoke them before UUID tree creation.
- The `type` argument is a raw key type, so callers must pass UUID-tree key types rather than unrelated Btrfs item types.
- The overflow check is separate from add; missing it in high-fanout UUID cases can let add fail late.
- Scanner lifecycle is semaphore and filesystem-closing sensitive, so external callers must respect creation/rescan serialization.

## Test/Build Signals

- Compile coverage should catch mismatches between transaction callers and the header signatures.
- API tests should cover transaction-wrapped add/remove, overflow preflight, creation, and scan entry invocation.
- Runtime signals include `-EINVAL` for missing UUID root, `-EOVERFLOW` from overflow preflight, and scanner warnings reported by the implementation.
