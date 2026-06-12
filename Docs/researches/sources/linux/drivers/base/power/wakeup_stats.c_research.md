# Research: sources/linux/drivers/base/power/wakeup_stats.c

## Purpose
This file exposes each `struct wakeup_source` as a standalone sysfs device under a dedicated `wakeup` class. It complements the per-device `power/` attributes by giving every wakeup source a stable object with detailed statistics.

## Important APIs/data structures
The file defines a `wakeup_class`, a set of `DEVICE_ATTR_RO` statistics files, and helper constructors around an internal `struct device` created for each wakeup source.

Important entry points are `wakeup_source_sysfs_add()`, `pm_wakeup_source_sysfs_add()`, and `wakeup_source_sysfs_remove()`. `wakeup_source_device_create()` is the internal object factory.

## Control flow
When a wakeup source is created, `wakeup.c` may call `wakeup_source_sysfs_add()`. That allocates a synthetic device, sets its class, parent, groups, release callback, driver data, and PM-not-required flag, then publishes it as `wakeup<id>`.

Reads of attributes like `event_count`, `active_time_ms`, `total_time_ms`, and `prevent_suspend_time_ms` fetch the underlying `struct wakeup_source` via `dev_get_drvdata()` and compute live values, including active-duration accumulation when the source is currently active.

Removal is simple: `wakeup_source_sysfs_remove()` unregisters the synthetic device, and the device release hook frees the wrapper object.

## Dependencies
This file depends on the wakeup-source lifetime and counters from `wakeup.c`, generic class/device APIs, and timekeeping helpers for millisecond conversions.

## Integration points
`wakeup.c` uses this file both for newly registered wakeup sources and for device-attached wakeup sources that were created before the parent device was registered. `sysfs.c` calls `pm_wakeup_source_sysfs_add()` during PM sysfs setup to ensure the backing wakeup-source device exists.

## Risks
The synthetic device lifetime must remain tied to the wakeup source lifetime without double unregister or dangling `drvdata`. The attribute readers do not take the wakeup-source lock, so they intentionally present a best-effort snapshot rather than a fully serialized one. That is acceptable for statistics but not for strict accounting.

## Test/build signals
Build signals are the `postcore_initcall` creating the class and the exported add/remove helpers. Runtime checks should verify that `class/wakeup/` devices appear for both virtual and device-backed wakeup sources, parent relationships are correct, and active statistics continue to advance while a source remains active.
