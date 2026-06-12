# Research: sources/linux/drivers/greybus/svc_watchdog.c

## Purpose

This file implements the SVC watchdog. It periodically pings the Greybus SVC, disables itself across system suspend, and either panics the kernel or schedules a userspace UniPro reset action when the SVC stops responding.

## Important APIs/Data Structures

- `struct gb_svc_watchdog` stores delayed work, the owning SVC pointer, enabled state, and a PM notifier.
- `SVC_WATCHDOG_PERIOD` is the two-second ping interval.
- `gb_svc_watchdog_create()`, `gb_svc_watchdog_destroy()`, `gb_svc_watchdog_enable()`, `gb_svc_watchdog_disable()`, and `gb_svc_watchdog_enabled()` are the public watchdog lifecycle/control APIs.
- `reset_work` is a global delayed work item used to invoke the userspace reset helper outside the watchdog work context.

## Control Flow

Creation allocates watchdog state, stores it on `svc->watchdog`, initializes delayed work, registers a PM notifier, and enables the watchdog. The delayed `do_work()` callback calls `gb_svc_ping()`. On success it reschedules itself when still enabled. On failure it either calls `panic("SVC is not responding")` or schedules `greybus_reset()` after half a second and disables further watchdog pings.

The PM notifier disables the watchdog before suspend and re-enables it after suspend. Destroy unregisters the PM notifier, disables and synchronously cancels delayed work, clears the SVC pointer, and frees the object.

`greybus_reset()` calls `/system/bin/start unipro_reset` with a fixed Android-style environment using `call_usermodehelper()`.

## Dependencies

The file depends on delayed workqueues, PM notifier infrastructure, sleep/delay helpers, `call_usermodehelper()`, and SVC ping/action definitions from `<linux/greybus.h>`. It is controlled by sysfs attributes implemented in `svc.c`.

## Integration Points

`svc.c` creates the watchdog after a successful SVC hello and destroys it during SVC deletion. Userspace controls enable state and bite action through the SVC device's `watchdog` and `watchdog_action` attributes. The watchdog calls back into SVC protocol code via `gb_svc_ping()`.

## Risks

The reset action assumes an Android userspace path and service name, so it may fail silently or be inappropriate on non-Android systems. `reset_work` is global, so multiple SVC instances would share one reset work object. Enable/disable state is not protected by a dedicated lock; callers rely on SVC lifecycle serialization and delayed-work cancellation. Panic action is intentionally fatal.

## Test/Build Signals

Build signals include PM notifier, delayed work, and `gb_svc_ping()` linkage. Runtime signals include watchdog sysfs showing enabled/disabled, periodic SVC ping traffic, suspend/resume disabling and re-enabling pings, and failure behavior matching the selected `watchdog_action`.
