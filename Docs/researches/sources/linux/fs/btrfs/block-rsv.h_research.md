# Research: sources/linux/fs/btrfs/block-rsv.h

## Purpose

`block-rsv.h` declares the Btrfs metadata block reserve interface. It defines reserve types, the `struct btrfs_block_rsv` accounting object, initialization/allocation/release APIs, consumption APIs used during tree block allocation, and small inline helpers for common reserve queries.

This header is the contract implemented by `block-rsv.c` and consumed by inode, transaction, extent-tree, chunk, and free-space-cache code.

## Important APIs and Data Structures

- `enum btrfs_rsv_type` identifies reserve ownership and behavior:
  - global overflow reserve,
  - delalloc reserve,
  - transaction reserve,
  - chunk/system reserve,
  - remap reserve,
  - delayed operations reserve,
  - delayed refs reserve,
  - tree-log reserve,
  - empty fallback reserve,
  - temporary reserve.
- `struct btrfs_block_rsv` contains:
  - `size`: target bytes for the logical operation.
  - `reserved`: bytes currently reserved.
  - `space_info`: backing allocation pool.
  - `lock`: protects reserve counters and flags.
  - `full`: fast fullness indicator.
  - `failfast`: return ENOSPC quickly instead of falling back.
  - `type`: one of `BTRFS_BLOCK_RSV_*`.
  - `qgroup_rsv_size` and `qgroup_rsv_reserved`: qgroup-side metadata reservation mirrors.
- Initialization APIs: `btrfs_init_block_rsv()`, `btrfs_init_root_block_rsv()`, `btrfs_alloc_block_rsv()`, `btrfs_init_metadata_block_rsv()`, `btrfs_init_global_block_rsv()`.
- Accounting APIs: `btrfs_block_rsv_add()`, `btrfs_block_rsv_refill()`, `btrfs_block_rsv_migrate()`, `btrfs_block_rsv_add_bytes()`, `btrfs_block_rsv_release()`, `btrfs_free_block_rsv()`.
- Consumption APIs: `btrfs_block_rsv_use_bytes()`, `btrfs_use_block_rsv()`, `btrfs_unuse_block_rsv()`.
- Query/update APIs: `btrfs_block_rsv_check()`, `btrfs_update_global_block_rsv()`, `btrfs_release_global_block_rsv()`, `btrfs_check_trunc_cache_free_space()`, `btrfs_block_rsv_full()`, `btrfs_block_rsv_reserved()`, `btrfs_block_rsv_size()`.

## Control Flow

Callers initialize a reserve with a type and backing `space_info`, add or refill bytes before an operation, use bytes when allocating tree blocks, and release excess when the operation completes. Root objects are wired to their preferred reserve through `btrfs_init_root_block_rsv()`, and `btrfs_use_block_rsv()` chooses between transaction, root, empty, global, and emergency paths.

`btrfs_unuse_block_rsv()` is a convenience rollback helper: it adds a block back into the reserve without growing `size`, then releases surplus according to the normal release policy.

The inline query helpers avoid unsynchronized direct reads. `btrfs_block_rsv_full()` intentionally uses `data_race()` for a fast approximate check; `btrfs_block_rsv_reserved()` and `btrfs_block_rsv_size()` take the spinlock to return stable values in contexts where stale direct reads would trigger KCSAN.

## Dependencies

The header includes Linux type/compiler/spinlock definitions and forward-declares Btrfs transaction, root, space-info, filesystem, and reserve-flush types. It avoids including larger Btrfs headers except where users need concrete reserve declarations.

Its APIs depend on the implementation’s integration with metadata reservation flushing, global root accounting, transaction state, chunk metadata reservation, and qgroup accounting.

## Integration Points

- `btrfs_inode.h` embeds a `struct btrfs_block_rsv` in each Btrfs inode for inode-local metadata reservations.
- Root and transaction code store pointers to filesystem-level reserves declared here.
- Chunk allocation uses the chunk reserve to update the chunk tree and system metadata.
- Delayed refs and delayed operations use dedicated reserves to avoid starving transaction completion.
- Tree-log code uses the tree-log reserve, with special fallback semantics in `block-rsv.c`.
- Free-space-cache truncation checks use the reserve availability API.

## Risks

- Direct field reads can race with updates; callers should use helper functions or hold `rsv->lock`.
- `full` is only a fast-path hint. Code requiring exact accounting must inspect locked `reserved` and `size`.
- Reserve type affects release routing and fallback behavior. Mis-typed reserves can push bytes to the wrong reserve or bypass intended ENOSPC handling.
- `space_info` must be initialized before add/refill/use/release operations. A null or wrong `space_info` corrupts global metadata accounting.
- Qgroup fields are not interchangeable with normal `size`/`reserved`; they model a different upper bound for quota metadata needs.

## Test/Build Signals

- Header users should compile without needing full definitions for forward-declared Btrfs types unless they dereference them.
- KCSAN/lockdep signals around reserve fields indicate callers may be reading `size`, `reserved`, or `full` incorrectly.
- ENOSPC tests should validate `btrfs_block_rsv_check()`, refill, migration, use/unuse, and release paths from consumers.
- Transaction teardown WARNs in `block-rsv.c` are important signals that a reserve declared here was not balanced by its caller.
