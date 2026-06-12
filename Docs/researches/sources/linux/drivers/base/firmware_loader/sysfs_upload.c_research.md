# Research: sources/linux/drivers/base/firmware_loader/sysfs_upload.c

## Purpose
`sysfs_upload.c` implements the persistent sysfs API that lets userspace initiate firmware updates on devices through a driver-supplied set of upload operations.

## Important APIs/Data Structures
The main runtime object is `struct fw_upload_priv`, defined in `sysfs_upload.h`, which tracks the registered `fw_upload`, callback ops, work item, progress, error state, remaining size, and active data pointer. Exported APIs are `firmware_upload_register()` and `firmware_upload_unregister()`. User-visible attributes include `status`, `error`, `cancel`, and `remaining_size`.

## Control Flow
Drivers call `firmware_upload_register()` with required ops (`cancel`, `prepare`, `write`, `poll_complete`). Registration allocates a persistent `fw_sysfs` device, allocates a non-cached paged `fw_priv`, and publishes the class device immediately. When userspace completes a `loading=0` write in `sysfs.c`, `fw_upload_start()` snapshots the received data into `fw_upload_priv`, marks progress as `receiving`, and queues `fw_upload_main()` on `system_long_wq`. The worker transitions through `prepare`, repeated `write` calls, and `poll_complete`, recording progress or errors, then resets firmware state and releases the parent-device reference.

## Dependencies
The file depends on `sysfs_upload.h`, the shared `fw_lock`, the paged-buffer helpers in `main.c`, module reference counting, workqueues, and the public firmware-upload API types from `<linux/firmware.h>`.

## Integration Points
`sysfs.c` hides or shows upload attributes via `fw_upload_is_visible()` and kicks off the worker through `fw_upload_start()`. Parent device drivers integrate by registering upload ops and interpreting the `dd_handle` stored in the returned `struct fw_upload`. User space interacts through the same `/sys/class/firmware/<name>` node used for payload reception.

## Risks
This path mixes persistent class-device lifetime with per-transfer temporary buffer state. Errors in progress tracking or cancellation handling can leave a device stuck busy or reuse stale data pointers. The worker intentionally leaves `remaining_size` untouched on error for diagnostics, which callers need to interpret correctly.

## Test/Build Signals
The file is only built with `CONFIG_FW_UPLOAD`. Runtime signals include visible upload attributes, transitions in `status`, structured `error` output once idle after failure, working cancellation, and proper cleanup on unregister with in-flight work flushed or canceled.
