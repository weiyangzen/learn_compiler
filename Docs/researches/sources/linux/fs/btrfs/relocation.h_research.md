# Research: sources/linux/fs/btrfs/relocation.h

## Purpose

`relocation.h` is the public interface for Btrfs block-group relocation, relocation-root maintenance, remap-tree translation, and relocation-specific snapshot/checksum hooks. It exposes the functions implemented by `relocation.c` and one policy helper that decides whether a block group should use the newer remap-tree relocation path.

## Important APIs and Data Structures

- `should_relocate_using_remap_tree(const struct btrfs_block_group *bg)` is the only inline implementation in this header. It returns true only when the filesystem has the `REMAP_TREE` incompat feature and the block group is neither system space nor metadata remap space.
- `btrfs_relocate_block_group()` is the main external entry point for relocating all extents in a block group.
- `btrfs_init_reloc_root()`, `btrfs_update_reloc_root()`, `find_reloc_root()`, and `btrfs_should_ignore_reloc_root()` expose relocation-root lifecycle and lookup behavior to transaction/backref paths.
- `btrfs_recover_relocation()` resumes or cleans relocation state after an interrupted mount-time operation.
- `btrfs_reloc_clone_csums()` and `btrfs_reloc_cow_block()` are hooks used during data writeback and tree block COW while relocation is active.
- `btrfs_reloc_pre_snapshot()` and `btrfs_reloc_post_snapshot()` integrate relocation with snapshot creation.
- `btrfs_get_reloc_bg_bytenr()` reports the logical start of the currently relocating block group under the relocation mutex.
- `btrfs_translate_remap()`, `btrfs_remove_extent_from_remap_tree()`, and `btrfs_last_identity_remap_gone()` expose remap-tree relocation support.

The header forward-declares the Btrfs structures needed by these APIs: filesystem info, roots, transactions, ordered extents, pending snapshots, extent buffers, block groups, paths, and chunk maps.

## Control Flow

Callers normally enter through `btrfs_relocate_block_group()`. That implementation chooses between legacy relocation and remap-tree relocation through `should_relocate_using_remap_tree()`. During legacy relocation, transaction code calls `btrfs_init_reloc_root()` and `btrfs_update_reloc_root()` as roots are modified; COW paths call `btrfs_reloc_cow_block()`; data relocation writeback calls `btrfs_reloc_clone_csums()`; snapshot creation is bracketed by the pre/post snapshot hooks.

For remap-tree relocation, address translation users call `btrfs_translate_remap()`, extent removal paths call `btrfs_remove_extent_from_remap_tree()`, and stripe-removal cleanup calls `btrfs_last_identity_remap_gone()` when the final identity remap for a chunk disappears.

## Dependencies

The header includes `<linux/types.h>` and relies on Btrfs constants/macros such as `btrfs_fs_incompat()`, `REMAP_TREE`, `BTRFS_BLOCK_GROUP_SYSTEM`, and `BTRFS_BLOCK_GROUP_METADATA_REMAP` being visible to includers before using the inline helper. Its function declarations depend on the implementation details in `relocation.c`, especially the active `fs_info->reloc_ctl` state, remap-tree root, and block-group accounting fields.

## Integration Points

- Balance, shrink, and profile-conversion code enter relocation through `btrfs_relocate_block_group()`.
- Transaction and tree COW code integrate through relocation-root update and COW hooks.
- Snapshot creation uses the reservation and post-snapshot relocation-root hooks.
- Ordered extent completion uses checksum cloning for relocated data extents.
- Remap-tree-aware address consumers use `btrfs_translate_remap()` before physical I/O mapping.
- Chunk/block-group cleanup uses the remap-tree removal APIs to keep remap items, identity items, and device/chunk state synchronized.

## Risks

- `should_relocate_using_remap_tree()` is a policy gate; using remap-tree relocation for system block groups or metadata remap groups would violate assumptions in `relocation.c`.
- Many functions are meaningful only while `fs_info->reloc_ctl` is active. Callers must tolerate no-op returns when relocation is not running.
- Remap-tree APIs depend on the incompat feature and remapped block-group flags; calling them without checking feature state must still handle a zero/no-op result.
- Snapshot and COW hooks run in transaction-sensitive paths, so reservation errors must propagate without leaving relocation roots half-linked.

## Test/Build Signals

- A successful build verifies that includers provide the concrete Btrfs block-group and feature definitions needed by the inline helper.
- Legacy relocation tests should exercise `btrfs_relocate_block_group()`, relocation-root creation/update, COW hooks, and crash recovery.
- Remap-tree tests should cover identity remaps, non-identity remaps, address translation truncation, range removal, and final identity-remap cleanup.
- Error-injection around relocation cancellation and transaction failures is important because the exported API is designed to recover or clean up partial relocation state.
