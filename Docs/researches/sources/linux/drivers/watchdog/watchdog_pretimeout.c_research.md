# Research: sources/linux/drivers/watchdog/watchdog_pretimeout.c

## Purpose
This file manages watchdog pretimeout governors and associates pretimeout-capable watchdog devices with a selected governor. It provides the policy dispatch point that runs when a watchdog pretimeout event is reported.

## Important APIs/data structures
Public symbols are `watchdog_notify_pretimeout()`, `watchdog_register_governor()`, and `watchdog_unregister_governor()`. Device-layer APIs are `watchdog_register_pretimeout()`, `watchdog_unregister_pretimeout()`, `watchdog_pretimeout_available_governors_get()`, `watchdog_pretimeout_governor_get()`, and `watchdog_pretimeout_governor_set()`. The governor list stores `struct governor_priv`; the device list stores `struct watchdog_pretimeout`.

## Control flow
Governors register under `governor_lock`; duplicate names are rejected. A governor whose name matches `WATCHDOG_PRETIMEOUT_DEFAULT_GOV` becomes `default_gov`, and devices without an explicit governor inherit it. Pretimeout-capable devices are added to `pretimeout_list` and assigned the current default. Sysfs get/set paths list and select governors by name. On notification, `pretimeout_lock` protects `wdd->gov` lookup and invokes `gov->pretimeout(wdd)` if one is selected.

## Dependencies
It depends on `linux/watchdog.h`, watchdog capability helpers such as `watchdog_have_pretimeout()`, `sysfs_streq()`, and the compile-time default governor macros defined in `watchdog_pretimeout.h`.

## Integration points
`watchdog_dev.c` calls registration/unregistration and exposes the governor sysfs attributes. Hardware drivers and software hrtimer pretimeout code call `watchdog_notify_pretimeout()`. Governor modules register `struct watchdog_governor` instances.

## Risks
The governor callback is invoked while holding a spinlock with interrupts disabled, so governor implementations must be safe in that context. Default governor replacement and unregister paths must avoid leaving stale `wdd->gov` pointers. The string-based sysfs selector depends on governor names fitting `WATCHDOG_GOV_NAME_MAXLEN`.

## Test/build signals
Build with `CONFIG_WATCHDOG_PRETIMEOUT_GOV` and each default governor choice. Runtime tests should register/unregister governors, select governors through sysfs, verify fallback to default after unregister, and trigger a pretimeout with and without a selected governor.
