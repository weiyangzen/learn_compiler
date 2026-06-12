# Research: sources/linux/kernel/power/power.h

## Purpose
`power.h` is the private coordination header for `kernel/power`. It declares shared hibernation, suspend, snapshot, swap, notifier, freezer, autosleep, wakelock, and debug interfaces used across the power-management implementation files.

## Important APIs/Data Structures
- `struct swsusp_info` is the on-image metadata header containing UTS identity, kernel version, memory size, CPU count, image page counts, and total image size.
- `struct snapshot_handle` is the stream cursor used by `snapshot_read_next()` and `snapshot_write_next()` to expose a hibernation image as page-sized chunks.
- `power_attr()` and `power_attr_ro()` generate common `struct kobj_attribute` definitions for `/sys/power`.
- Hibernation flags `SF_PLATFORM_MODE`, `SF_NOCOMPRESS_MODE`, `SF_CRC32_MODE`, `SF_HW_SIG`, and `SF_COMPRESSION_ALG_LZ4` define cross-kernel image-header semantics.
- Suspend test levels `TEST_NONE` through `TEST_FREEZER` are shared by suspend and hibernation debug paths.
- Inline wrappers `suspend_freeze_processes()` and `suspend_thaw_processes()` adapt freezer behavior to `CONFIG_SUSPEND_FREEZER`.
- `pm_sleep_disable_secondary_cpus()` and `pm_sleep_enable_secondary_cpus()` wrap cpuidle pause/resume around CPU hotplug suspend helpers.

## Control Flow
The header does not own runtime control flow, but it defines cross-file contracts. Snapshot producers call `snapshot_read_next()` and consume `data_of(handle)` until zero. Snapshot consumers call `snapshot_write_next()`, write to `data_of(handle)`, then finalize and validate with `snapshot_write_finalize()` and `snapshot_image_loaded()`.

Suspend flows use the freezer inline helpers from `suspend.c`, while hibernation flows use the lower-level process freezer functions directly. Swap image save and restore share the same `SF_*` flags declared here, so `hibernate.c` and `swap.c` interpret compression, CRC, platform, and hardware-signature state consistently.

## Dependencies
- Public kernel PM headers: `linux/suspend.h`, `linux/suspend_ioctls.h`, `linux/freezer.h`, `linux/cpu.h`, `linux/cpuidle.h`, and `linux/crypto.h`.
- Architecture hibernation header hooks when `CONFIG_ARCH_HIBERNATION_HEADER` is enabled.
- Config-gated declarations for `CONFIG_HIBERNATION`, `CONFIG_SUSPEND`, `CONFIG_PM_TEST_SUSPEND`, `CONFIG_PM_SLEEP`, `CONFIG_HIGHMEM`, `CONFIG_PM_SLEEP_DEBUG`, `CONFIG_SUSPEND_FREEZER`, `CONFIG_PM_AUTOSLEEP`, and `CONFIG_PM_WAKELOCKS`.

## Integration Points
- Shared by `hibernate.c`, `main.c`, `process.c`, `snapshot.c`, `suspend.c`, `swap.c`, `user.c`, and `wakelock.c`.
- Bridges architecture code through `swsusp_save()`, `restore_highmem()`, architecture header helpers, and hibernation image protection.
- Bridges userspace ABI definitions from suspend ioctls to `/dev/snapshot`.
- Centralizes declarations for `/sys/power` helpers and image sizing globals.

## Risks
- The `SF_*` flag values are ABI-like between the saving kernel and boot kernel; changing them can break resume compatibility.
- `struct swsusp_info` is page-aligned and stored in the hibernation image stream; layout changes require compatibility review.
- Config stubs must preserve behavior expectations when features are disabled, for example returning `-ENOSYS` for suspend or zero for unavailable optional hooks.
- The comment spelling around hibernation flags contains typos, but the values are behaviorally significant.

## Test/Build Signals
- Successful compilation across config combinations is the main signal for this header.
- Hibernation image read/write tests validate the `snapshot_handle`, `swsusp_info`, and `SF_*` contracts.
- Suspend tests validate freezer wrappers and PM test level constants.
- Autosleep and wakelock sysfs builds verify the optional declarations match their implementation files.
