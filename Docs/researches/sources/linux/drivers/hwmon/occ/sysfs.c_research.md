# Research: sources/linux/drivers/hwmon/occ/sysfs.c

## Purpose
This file implements the non-hwmon management/status sysfs attributes for IBM OCC devices. It exposes OCC active control, master status, throttling flags, OCC state/mode, present OCC count, IPS status, GPU throttle status, and communication error state.

## Important APIs/data structures
- `occ_active_store()` parses boolean writes and calls `occ_active()` to start or stop common hwmon polling/registration.
- `occ_sysfs_show()` formats indexed status attributes from `struct occ_poll_response_header`, returning inactive-state defaults or `-ENODATA` markers when appropriate.
- `occ_error_show()` returns the final communication/safe-state error tracked by common code.
- Static `SENSOR_DEVICE_ATTR` definitions build the `occ_sysfs` attribute group.
- `occ_sysfs_poll_done()` compares current and previous poll status fields and sends `sysfs_notify()` for changed attributes.
- `occ_setup_sysfs()` and `occ_shutdown_sysfs()` create and remove the management attribute group.

## Control flow
Common setup calls `occ_setup_sysfs()` before optional activation. Reading most status attributes triggers `occ_update_response()` if the OCC is active, then decodes the cached poll response. Writing `occ_active` activates or deactivates the dynamic hwmon device through common code. After every poll, common code calls `occ_sysfs_poll_done()`, which notifies userspace of changed status bits and records previous values.

## Dependencies
The file depends on sysfs, hwmon-sysfs attribute helpers, bit operations, string-to-bool parsing, kernel hweight helpers, and structures/functions from `common.h`.

## Integration points
It is compiled into the common OCC module with `common.c`. Transport drivers do not call it directly except through common lifecycle functions. Userspace can use these attributes even when dynamic sensor hwmon registration is inactive, especially to turn OCC polling on or observe current OCC error state.

## Risks
Inactive-state handling returns `0` for `occ_active` and `-ENODATA` as a printed value for most status fields, which differs from returning a sysfs read error. `occ_error_show()` ignores the return value from `occ_update_response()` and reports the stored error field. Notification correctness depends on `prev_*` fields being updated consistently after each poll.

## Test/build signals
Build signals include successful linkage with common OCC functions. Runtime signals include sysfs group creation on transport probe, boolean writes to `occ_active` creating/removing hwmon sensors, status reads reflecting poll response fields, `occ_error` updating after repeated communication failures or safe-state timeout, and `poll()`/inotify style userspace seeing notifications on changed status attributes.
