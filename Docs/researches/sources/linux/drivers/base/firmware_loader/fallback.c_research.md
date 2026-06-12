# Research: sources/linux/drivers/base/firmware_loader/fallback.c

## Purpose
`fallback.c` implements the sysfs-based firmware fallback mechanism used when direct firmware lookup fails and policy allows user space to provide the blob.

## Important APIs/Data Structures
The main entry point is `firmware_fallback_sysfs()`. Supporting helpers include `kill_pending_fw_fallback_reqs()`, `fw_fallback_set_cache_timeout()`, and `fw_fallback_set_default_timeout()`. Pending requests are tracked in the private `pending_fw_head` list, and actual transfer goes through `struct fw_sysfs` plus `struct fw_priv`.

## Control Flow
`firmware_fallback_sysfs()` first checks policy through `fw_run_sysfs_fallback()`: sysctl overrides, `FW_OPT_NOFALLBACK_SYSFS`, and LSM approval all matter. If enabled, `fw_load_from_user_helper()` acquires the usermodehelper lock, creates a `fw_sysfs` instance, and calls `fw_load_sysfs_fallback()`. That function adds the temporary class device, links the request into `pending_fw_head`, optionally emits a uevent, waits for completion or timeout, aborts on failure, then deletes and puts the helper device. `kill_pending_fw_fallback_reqs()` can asynchronously abort waiting requests during suspend or shutdown.

## Dependencies
The file depends on the sysfs helper definitions in `sysfs.h`, firmware state helpers in `firmware.h`, the global `fw_lock`, usermodehelper synchronization, sysctl-backed fallback config, and LSM hooks such as `security_kernel_load_data()`.

## Integration Points
`firmware_loader/main.c` calls `firmware_fallback_sysfs()` only after direct file, optional compressed file, and optional platform-firmware lookup fail. Suspend/shutdown caching code in `main.c` also uses the abort helpers here to avoid long waits in unsafe power-management states.

## Risks
This path is intentionally policy-heavy and can hang forever when no uevent is used and timeout is forced to `MAX_JIFFY_OFFSET`. Request lifetime crosses user space, sysfs, and PM/shutdown contexts, so the pending-list and abort semantics are critical. Systems that enable this without a functioning userspace agent will see firmware loads stall or fail after long timeouts.

## Test/Build Signals
The file is only built with `CONFIG_FW_LOADER_USER_HELPER`. Observable signals include creation of `/sys/class/firmware/<name>`, emitted `KOBJ_ADD` events with `FIRMWARE=` metadata, timeout behavior, suspend-triggered aborts of non-uevent requests, and sysctl influence over fallback enablement.
