# Research: sources/linux/fs/btrfs/fs.h

## Purpose

`fs.h` is a core Btrfs header that defines filesystem-wide constants, state bits, mount option bits, feature support masks, major runtime data structures, and inline helpers used across the filesystem. In this subset it is especially important because free-space cache/tree code depends on block sizes, mount flags, feature flag macros, `btrfs_fs_info`, zoned-mode detection, free clusters, discard control, and checksum declarations.

## Important APIs/Data Structures

- Block and extent constants: `BTRFS_MIN_BLOCKSIZE`, `BTRFS_MAX_BLOCKSIZE`, `BTRFS_MAX_EXTENT_SIZE`, `BTRFS_MAX_TRIM_LENGTH`, superblock size/offset constants, and metadata sizing helpers.
- Runtime filesystem state bits include shutdown, read-only, remounting, log replay, device replace, dummy fs info, checksum-ignore, and emergency shutdown states.
- `fs_info->flags` bits include open/closing state, quota, free-space tree creation/untrusted state, discard running, cleanup of space cache v1, unfinished drops, feature changed, and other global runtime markers.
- Mount option bits include space cache, free-space tree, discard sync/async, nodatacow, nodatasum, compression, ref-verify, ignored checksum/super flags, and related options.
- Feature support masks define supported compat-ro and incompat features, stable/experimental incompat sets, and safe set/clear masks.
- `struct btrfs_free_cluster` stores clustered allocator state with locks, extent tree, max size, window start, fragmented flag, block-group pointer, and block-group list node.
- `struct btrfs_discard_ctl` stores async discard workqueue state, discard lists, rates, filter sizes, counters, and saved discard bytes.
- `enum btrfs_exclusive_operation` identifies mutually exclusive long-running operations.
- `struct btrfs_commit_stats`, `struct btrfs_delayed_root`, and especially `struct btrfs_fs_info` define central filesystem state.
- Inline helpers cover allocation GFP masks, folio/inode/fs_info conversion, generation accessors, csum leaf calculation, metadata reservation sizing, zoned-mode test, max extent counting, block-per-folio calculation, feature flag macros, mount option macros, closing/shutdown checks, and sanity-test state checks.
- Checksum declarations define `struct btrfs_csum_ctx` and checksum helper prototypes.

## Control Flow

Most of this file is declarative, but the inline helpers shape subsystem control flow. Feature users call macros such as `btrfs_set_fs_compat_ro()` or `btrfs_fs_incompat()`, which expand to typed flag helpers implemented in `fs.c`. Mount-option users call `btrfs_test_opt()`, `btrfs_set_opt()`, and `btrfs_clear_opt()` against `fs_info->mount_opt`.

Allocator and cache code use `btrfs_is_zoned()` to branch into zoned-specific behavior. Metadata reservation callers use `btrfs_calc_insert_metadata_size()` for insertions that may split nodes and `btrfs_calc_metadata_size()` for COW-only modifications. Shutdown logic checks `btrfs_is_shutdown()` or calls `btrfs_force_shutdown()` to set `fs_error`, mark emergency shutdown, log a critical message, and notify fs error reporting.

Generation helpers use `READ_ONCE()`/`WRITE_ONCE()` to formalize access to transaction generation fields. The comments constrain when direct reads are valid and when helper access is required.

## Dependencies

`fs.h` pulls in Linux block, sizing, time, atomic, percpu, completion, lock, list, page cache, radix tree, workqueue, wait, rbtree, xxhash, and filesystem error headers. It includes Btrfs UAPI tree definitions plus local `extent-io-tree.h`, `async-thread.h`, `block-rsv.h`, and `messages.h`.

The header forward declares many central Btrfs types to avoid forcing every user to include their full definitions. `struct btrfs_fs_info` still directly references numerous subsystem structures, locks, lists, workqueues, roots, devices, block reservations, discard control, qgroup state, zoned state, and debug-only fields.

## Integration Points

- `free-space-cache.c` uses `btrfs_fs_info`, mount option flags, `btrfs_is_zoned()`, `btrfs_free_cluster`, `btrfs_discard_ctl`, allocation mask helper, and block-size fields.
- `free-space-tree.c` uses feature macros, free-space tree state flags, block-group cache tree, and transaction fs info fields.
- `fs.c` implements checksum, exclusive-operation, block-size, and feature flag prototypes declared here.
- `inode-item.c` uses `BTRFS_MAX_EXTENT_SIZE` through other includes and uses fs_info sector/node sizes and metadata state during truncation.
- Sysfs, transaction, cleaner, discard, device management, qgroups, relocation, and block-group code all use fields from `struct btrfs_fs_info`.

## Risks

- `struct btrfs_fs_info` is very broad; field ownership and lock comments are critical. Reading or writing fields without the documented lock or helper can race.
- Feature support masks encode mount compatibility. Incorrect changes can allow unsupported filesystems to mount or reject valid ones.
- Mount option bits are positional and part of broad option parsing/showing behavior; adding bits requires updating option display elsewhere, as noted in the comment.
- `btrfs_force_shutdown()` intentionally does not use ordinary fs error handling and does not directly flip read-only state; callers need to understand freeze/thaw behavior.
- `EXPORT_FOR_TESTS` changes symbol visibility depending on sanity-test configuration, so tests may compile against helpers that are static in production builds.
- Experimental feature masks and block-size support change with `CONFIG_BTRFS_EXPERIMENTAL`, affecting compatibility expectations.

## Test/Build Signals

- `static_assert(sizeof(struct btrfs_super_block) == BTRFS_SUPER_INFO_SIZE)` catches superblock layout drift.
- Configuration-dependent builds validate debug minimum block size, experimental feature masks, highmem block-size restrictions, and sanity-test visibility.
- Runtime feature changes should set `BTRFS_FS_FEATURE_CHANGED`; shutdown should set `BTRFS_FS_STATE_EMERGENCY_SHUTDOWN` and report via filesystem error infrastructure.
- Mount option and feature-mask tests should cover free-space tree, space cache, discard, and experimental feature combinations.
