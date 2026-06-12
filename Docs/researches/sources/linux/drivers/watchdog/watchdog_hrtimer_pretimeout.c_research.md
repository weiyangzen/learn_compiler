# Research: sources/linux/drivers/watchdog/watchdog_hrtimer_pretimeout.c

## Purpose
This file implements framework-managed watchdog pretimeout delivery using an hrtimer. It is used when a watchdog can support pretimeout semantics in software even though the hardware/device does not advertise `WDIOF_PRETIMEOUT`.

## Important APIs/data structures
The exported-internal helpers are `watchdog_hrtimer_pretimeout_init()`, `watchdog_hrtimer_pretimeout_start()`, and `watchdog_hrtimer_pretimeout_stop()`. The timer callback recovers `struct watchdog_core_data` from `pretimeout_timer` and calls `watchdog_notify_pretimeout(wd_data->wdd)`.

## Control flow
Initialization sets up `wd_data->pretimeout_timer` on `CLOCK_MONOTONIC`. Start checks whether the device lacks hardware pretimeout support and whether the requested pretimeout is valid; if so, it arms the timer for `timeout - pretimeout` seconds relative to the last framework ping/start. Otherwise it cancels the software pretimeout timer. Stop always cancels it.

## Dependencies
The file depends on `hrtimer`, `struct watchdog_core_data`, `struct watchdog_device`, `watchdog_pretimeout_invalid()`, and `watchdog_notify_pretimeout()`. It is tied to `watchdog_dev.c`, which invokes these helpers after successful start and ping and during stop/unregister.

## Integration points
It bridges the generic watchdog device layer and the pretimeout governor system. The actual policy action is not here; it is selected via `watchdog_pretimeout.c` and any registered governor.

## Risks
The start condition is subtle: devices with native `WDIOF_PRETIMEOUT` must not also receive this software timer. Timer arming must track timeout and pretimeout updates closely or userspace may receive pretimeout at the wrong moment. The callback assumes `wd_data->wdd` remains valid while the timer is active, so unregister paths must cancel the timer.

## Test/build signals
Build with `CONFIG_WATCHDOG_HRTIMER_PRETIMEOUT` and pretimeout governor options. Runtime tests should verify software pretimeout delivery, cancellation when pretimeout is invalid or disabled, no duplicate delivery for native hardware pretimeout devices, and cleanup during watchdog stop/unregister.
