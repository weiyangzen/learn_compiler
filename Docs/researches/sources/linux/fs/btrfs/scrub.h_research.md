# Research: sources/linux/fs/btrfs/scrub.h

## Purpose

`scrub.h` declares the public Btrfs scrub interface used by the rest of the filesystem. It exposes entry points to start scrub or device-replace scrub on a device, pause and resume all running scrubs, cancel all scrubs or one device scrub, and query scrub progress. The header intentionally keeps implementation details private to `scrub.c`.

## Important APIs and Data Structures

The header forward-declares `struct btrfs_fs_info`, `struct btrfs_device`, and `struct btrfs_scrub_progress` so callers do not need the full scrub implementation types.

`btrfs_scrub_dev(struct btrfs_fs_info *fs_info, u64 devid, u64 start, u64 end, struct btrfs_scrub_progress *progress, bool readonly, bool is_dev_replace)` starts scrub for one device ID and physical byte range. `readonly` controls whether repaired sectors may be written back, while `is_dev_replace` switches the flow into device-replacement copy semantics. If `progress` is non-null, it is filled with final progress or a fallback `last_physical` on early setup failure.

`btrfs_scrub_pause(struct btrfs_fs_info *fs_info)` requests all active scrubs in the filesystem to reach a paused point. `btrfs_scrub_continue(struct btrfs_fs_info *fs_info)` releases that pause request.

`btrfs_scrub_cancel(struct btrfs_fs_info *info)` requests cancellation of all running scrubs for the filesystem and waits until they exit. `btrfs_scrub_cancel_dev(struct btrfs_device *dev)` requests cancellation of the active scrub associated with one device and waits for `dev->scrub_ctx` to clear.

`btrfs_scrub_progress(struct btrfs_fs_info *fs_info, u64 devid, struct btrfs_scrub_progress *progress)` copies the active progress counters for a device scrub.

## Control Flow

Callers start work through `btrfs_scrub_dev()`. The implementation creates private scrub state, registers it on the selected `btrfs_device`, runs superblock and chunk scrub, copies the final `btrfs_scrub_progress` to the caller when requested, and unregisters the device context.

Pause and continue are filesystem-wide controls. A transaction commit, freeze path, or management caller can call pause, wait until active scrubs report paused, perform work that must not race with scrub, then call continue to wake scrub workers.

Cancellation has two control paths. Filesystem-wide cancellation sets a global scrub cancel request and waits for all running scrubs to finish. Per-device cancellation sets the active scrub context's private cancel request and waits until the device no longer points at that context.

Progress lookup is read-only and device-scoped. It finds the device by ID, checks whether a scrub context is active, and copies the context's statistics if present.

## Dependencies

The header only includes `<linux/types.h>` for fixed-width integer and boolean types used in the prototypes. It depends conceptually on Btrfs core types supplied by other headers, but it avoids including those full definitions by using forward declarations.

## Integration Points

This header is the integration boundary between scrub internals and the rest of Btrfs. User-triggered scrub ioctls, device-replace orchestration, transaction/freeze code that needs to pause scrub, cancellation paths, and status-query paths can include this header without depending on private scrub data structures such as `struct scrub_ctx` or `struct scrub_stripe`.

The `btrfs_scrub_progress` pointer is the status data exchange point. The implementation owns synchronization and copies a coherent snapshot to callers.

## Risks

The prototypes expose blocking operations. Start, pause, cancel, and per-device cancel can wait for IO, worker completion, block-group transitions, or other scrub state changes, so callers must use them from contexts where sleeping is legal.

The `start` and `end` parameters are physical offsets on the selected device, not logical filesystem addresses. Callers passing logical ranges would scrub the wrong device extent range or receive no work.

`readonly` and `is_dev_replace` materially change behavior. Passing the wrong mode can either suppress intended repair writes or enable replacement-copy semantics with stricter block-group and target-device assumptions.

The header does not encode locking requirements in the type system. Callers must rely on the implementation's internal locking and avoid holding locks that would conflict with scrub's waits, transaction pauses, or device-list locking.

## Test and Build Signals

Build signals are straightforward: external Btrfs code should compile against these declarations with only `linux/types.h` and the relevant full type definitions available at call sites. Signature drift between `scrub.h` and `scrub.c` should fail compilation.

Functional test signals should confirm that callers can start scrub, start read-only scrub, start device-replace scrub, pause and resume active scrub, cancel all active scrub, cancel a single device scrub, and query progress for active, inactive, and missing devices. Expected return behavior includes `-ENODEV` for missing devices, `-ENOTCONN` for progress/cancel without an active scrub, and `-EINPROGRESS` when another scrub or incompatible device replace is already running.
