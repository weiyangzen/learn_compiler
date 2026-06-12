# Research: sources/linux/fs/btrfs/ref-verify.h

## Purpose
This header exposes the debug-only Btrfs reference-verification interface. When `CONFIG_BTRFS_DEBUG` is enabled and the `REF_VERIFY` mount option is active, the implementation builds and maintains an in-memory model of extent references to detect inconsistent delayed-reference updates.

## Important APIs/Data Structures
- Public debug APIs are `btrfs_build_ref_tree`, `btrfs_free_ref_cache`, `btrfs_ref_tree_mod`, and `btrfs_free_ref_tree_range`.
- `btrfs_init_ref_verify()` initializes `fs_info->ref_verify_lock` and `fs_info->block_tree` in debug builds.
- In non-debug builds, every public API is an inline no-op, and `btrfs_ref_tree_mod()` returns success.
- The header forward-declares `struct btrfs_fs_info` and `struct btrfs_ref`; debug builds include spinlock support because the verifier state is protected by `fs_info->ref_verify_lock`.

## Control Flow
Filesystem initialization calls `btrfs_init_ref_verify()`. If debug verification is compiled in, mount can call `btrfs_build_ref_tree()` to scan the extent tree and seed the verifier cache. Delayed-reference updates call `btrfs_ref_tree_mod()` to mirror add/drop operations in the verifier model. Block-group removal or cache cleanup calls the range/free helpers.

When `CONFIG_BTRFS_DEBUG` is absent, the same call sites compile against no-op helpers, so production builds do not allocate verifier structures or enforce verifier checks.

## Dependencies
This header depends on Linux types and rb-tree type declarations. The debug branch also depends on spinlocks and on `btrfs_fs_info` fields defined elsewhere: `ref_verify_lock`, `block_tree`, and mount options.

## Integration Points
- Mount/ref-cache initialization uses `btrfs_init_ref_verify()` and `btrfs_build_ref_tree()`.
- Delayed-reference code passes `struct btrfs_ref` changes to `btrfs_ref_tree_mod()`.
- Extent-tree/block-group cleanup uses `btrfs_free_ref_tree_range()` and unmount uses `btrfs_free_ref_cache()`.
- The mount option gate is enforced in the implementation, while this header provides compile-time gating.

## Risks
- Call sites must tolerate the API being a no-op in non-debug builds; verifier results cannot be required for normal correctness.
- `btrfs_init_ref_verify()` assumes the relevant `btrfs_fs_info` members exist and are only used when debug support is compiled.
- Any change to `struct btrfs_ref` semantics must be reflected in `ref-verify.c`, or the verifier may report false positives or miss real reference mismatches.

## Test/Build Signals
- Non-debug builds should compile with no references to verifier internals and no runtime behavior changes.
- Debug builds should compile the full implementation and initialize the rb-tree and spinlock.
- Useful tests mount with `REF_VERIFY`, perform extent allocation, sharing, dropping, block-group removal, and unmount, and confirm no verifier errors are emitted for valid operations.
