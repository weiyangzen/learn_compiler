# Research: sources/linux/include/linux/watchdog.h

## Purpose
This header declares the generic watchdog device framework API used by watchdog timer drivers. It defines watchdog operation callbacks, device state, status bits, helper functions, registration APIs, suspend/resume hooks, restart priority support, and devres registration.

## Important APIs/data structures
- `struct watchdog_ops` contains mandatory `start()` and optional stop, ping, status, timeout, pretimeout, time-left, restart, and ioctl callbacks.
- `struct watchdog_device` stores identity, parent device, sysfs groups, info/ops/governor pointers, boot status, timeout settings, hardware heartbeat limits, notifier blocks, driver/core data, status flags, and deferred registration link.
- Status bits include active, nowayout, stop-on-reboot, hardware-running, stop-on-unregister, and no-ping-on-suspend.
- Helpers include `watchdog_active()`, `watchdog_hw_running()`, setters for nowayout/stop behavior, timeout and pretimeout validation, and driver-data get/set.
- APIs include `watchdog_init_timeout()`, register/unregister, suspend/resume, restart priority, last hardware keepalive, and `devm_watchdog_register_device()`.

## Control flow
A driver fills `watchdog_device` and `watchdog_ops`, initializes timeout policy, and registers with the core. The core invokes callbacks for start/stop/ping/ioctl/restart and manages status bits, reboot/restart/PM notifiers, sysfs attributes, and deferred registration. Pretimeout events call a configured governor or log an alert fallback.

## Dependencies
The header depends on bit operations, limits, notifiers, printk, UAPI watchdog definitions, device/module declarations, and optional pretimeout governor configuration.

## Integration points
Hardware watchdog drivers, the watchdog character device core, sysfs, reboot/restart notifier chains, PM suspend/resume, and pretimeout governors all integrate through this structure.

## Risks
`nowayout` prevents stopping the device once active, so status flags must be set carefully. Timeout validation mixes seconds with millisecond internal limits and can overflow if unchecked. Hardware-running state must reflect bootloader or firmware-started watchdogs to avoid accidental resets. Driver data should be accessed only through helpers.

## Test/build signals
Build with watchdog core, nowayout, pretimeout governor, and representative drivers. Runtime signals include register/unregister, start/stop/ping, timeout changes, pretimeout notification, reboot stop/restart behavior, suspend/resume handling, and devres cleanup.
