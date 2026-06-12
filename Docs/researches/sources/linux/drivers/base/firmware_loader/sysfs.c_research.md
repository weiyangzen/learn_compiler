# Research: sources/linux/drivers/base/firmware_loader/sysfs.c

## Purpose
`sysfs.c` provides the firmware class and per-request sysfs interfaces used by the userspace fallback mechanism and by firmware upload support.

## Important APIs/Data Structures
The central object is `struct fw_sysfs`, which embeds a `struct device`, a `fw_priv`, and optional upload-private data. Public helpers are `register_sysfs_loader()`, `unregister_sysfs_loader()`, `fw_create_instance()`, and `__fw_load_abort()`. The user-visible attributes are `loading` plus the `data` binary attribute, with optional upload-related attributes exposed through `fw_upload_is_visible()`.

## Control Flow
`register_sysfs_loader()` registers the `firmware` class and optional sysctl table. For each request, `fw_create_instance()` initializes a class device under the requesting parent. Userspace drives the fallback protocol through the `loading` file: writing `1` resets and starts loading, writing `0` maps/validates data, marks the request done, and optionally starts an upload worker, while `-1` aborts the request. Actual payload transfer happens through `firmware_data_write()` into either a preallocated buffer or lazily grown pages; `firmware_data_read()` allows reading the intermediate data back.

## Dependencies
The file depends on `sysfs.h` and `firmware.h`, the global `fw_lock`, security hooks for post-load validation, optional paged-buffer support, and optional firmware upload helpers from `sysfs_upload.c`.

## Integration Points
`fallback.c` creates and destroys these class devices when using userspace fallback. `main.c` shares the same `fw_priv` object and later calls `assign_fw()`. `sysfs_upload.c` extends the same device with secure-update state when a driver has registered a firmware upload interface.

## Risks
Correctness depends on strict sequencing around `fw_lock`, the `loading` control values, and `fw_state_*` transitions. There is an acknowledged window where user space may still write `loading` after completion/abort but before attribute removal. Capability checks on `data` writes (`CAP_SYS_RAWIO`) also mean policy failures are possible even when the sysfs device exists.

## Test/Build Signals
The file is built when `CONFIG_FW_LOADER_SYSFS` is enabled and becomes user-visible when fallback or upload support is active. Signals include existence of `/sys/class/firmware`, `timeout` class attribute under user-helper builds, per-request `loading` and `data` files, and correct timeout/abort behavior when user space drives or ignores a fallback request.
