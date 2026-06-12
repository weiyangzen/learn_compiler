# Research: sources/linux/drivers/base/power/wakeup.c

## Purpose
This file implements the kernel wakeup-source framework. It tracks wakeup sources, their statistics, the global wakeup event counters used to abort suspend, and the debugfs reporting surface for wakeup activity.

## Important APIs/data structures
The primary object is `struct wakeup_source`, stored per device in `dev->power.wakeup` and globally on the `wakeup_sources` SRCU-protected list. Global state includes `combined_event_count`, `saved_count`, `events_check_enabled`, `pm_abort_suspend`, and the remembered `wakeup_irq` values.

Key APIs are `wakeup_source_register()`, `wakeup_source_unregister()`, `device_wakeup_enable()`, `device_wakeup_disable()`, `device_set_wakeup_capable()`, `device_set_wakeup_enable()`, `pm_stay_awake()`, `pm_relax()`, `pm_wakeup_ws_event()`, `pm_wakeup_dev_event()`, `pm_wakeup_pending()`, `pm_get_wakeup_count()`, `pm_save_wakeup_count()`, `pm_system_wakeup()`, and `pm_system_irq_wakeup()`.

## Control flow
Registration allocates a wakeup source, creates its sysfs device if appropriate, initializes locks and a timer, and adds it to the SRCU list. Device enablement then attaches that wakeup source to `dev->power.wakeup`.

Wakeup events follow two patterns. `pm_stay_awake()` and `pm_relax()` mark an explicit processing interval. `pm_wakeup_ws_event()` reports an event with an expected timeout and uses the per-source timer to close the interval automatically if the caller does not relax it earlier.

Activation increments the in-progress portion of `combined_event_count`, records timestamps, and optionally aborts suspend. Deactivation updates statistics, decrements the in-progress count while incrementing the completed-event count, and wakes waiters when no events are still in flight.

Global suspend coordination uses `pm_save_wakeup_count()` to snapshot a stable event count before a sleep transition and `pm_wakeup_pending()` to abort if new events arrive or if `pm_abort_suspend` has been raised.

## Dependencies
The file depends on driver-core devices, SRCU, timers, debugfs, wait queues, suspend core helpers such as `s2idle_wake()`, and wakeirq management from `wakeirq.c`.

## Integration points
`sysfs.c` exposes many per-device wakeup fields directly from `dev->power.wakeup`. `wakeup_stats.c` creates a separate sysfs class with one device per wakeup source. `wakeirq.c` attaches `struct wake_irq` pointers to wakeup sources for system suspend arming and disarming. Suspend core code uses the global wakeup count APIs to coordinate `/sys/power/wakeup_count`.

## Risks
The combined counter packs total events and in-progress events into one atomic integer, so the encoding must stay consistent with `IN_PROGRESS_BITS`. Lifetime rules are subtle because wakeup sources are walked under SRCU but also carry timers and per-source locks. Statistic fields are approximate in some places by design, and explicit comments call out races around event counts and timer-driven deactivation.

## Test/build signals
Build signals include exported symbols, `postcore_initcall` debugfs setup, and `CONFIG_PM_AUTOSLEEP` conditionals. Runtime validation should check wakeup_count stability under concurrent events, suspend aborts on hard wakeups, timer-based expiration accounting, debugfs `wakeup_sources` output, and proper sysfs behavior for dynamically enabled wake-capable devices.
