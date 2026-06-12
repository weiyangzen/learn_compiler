# Research: sources/linux/drivers/watchdog/watchdog_core.h

## Purpose
This private header defines watchdog core internals shared with watchdog device code. It sets the maximum device count, declares internal registration/device lifecycle functions, and describes per-watchdog character-device state.

## Important APIs/data structures
`MAX_DOGS` limits watchdog IDs to 32. `struct watchdog_core_data` stores the internal device, cdev, back-pointer to `watchdog_device`, mutex, keepalive timing, open deadline, hrtimer, kthread work, optional pretimeout hrtimer, and internal status bits `_WDOG_DEV_OPEN`, `_WDOG_ALLOW_RELEASE`, and `_WDOG_KEEPALIVE`. It declares `watchdog_dev_register()`, `watchdog_dev_unregister()`, `watchdog_dev_init()`, and `watchdog_dev_exit()`.

## Control flow
The header itself has no runtime flow, but its inline helpers shape core behavior. `watchdog_have_pretimeout()` reports pretimeout support if the device advertises `WDIOF_PRETIMEOUT` or if hrtimer pretimeout support is configured. The hrtimer pretimeout helpers are either declared or compiled as no-op inline stubs.

## Dependencies
It includes cdev, device, hrtimer type, init, kthread, mutex type, type, and public watchdog headers. It is intended for internal watchdog subsystem files, not general drivers.

## Integration points
`watchdog_core.c` uses `MAX_DOGS` for ID allocation and calls the declared `watchdog_dev_*` routines. Watchdog device implementation code uses `struct watchdog_core_data` to manage `/dev/watchdog*` character-device state.

## Risks
Changing `MAX_DOGS` affects ID allocation and user-visible device limits. Changes to `watchdog_core_data` must stay synchronized with watchdog device code that manages timers, locks, opens, and keepalive work. Pretimeout helper stubs must preserve call sites when the config is disabled.

## Test/build signals
Build validation requires both pretimeout configurations: `CONFIG_WATCHDOG_HRTIMER_PRETIMEOUT` enabled and disabled. Runtime behavior is indirectly tested through watchdog open/close, keepalive, pretimeout, and registration paths in the core and device implementation.
