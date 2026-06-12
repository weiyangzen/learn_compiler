# Research: sources/linux/drivers/watchdog/xen_wdt.c

## Purpose
This file implements a Xen hypervisor watchdog driver. It exposes a standard watchdog device backed by `SCHEDOP_watchdog` hypercalls.

## Important APIs/data structures
The driver uses a global `struct sched_watchdog wdt`, `wdt_expires` timestamp, a static `watchdog_device`, and a synthetic platform device/driver pair named `xen_wdt`. Watchdog ops are start, stop, ping, and get_timeleft.

## Control flow
Module init exits outside Xen domains, registers the platform driver, and creates a platform device. Probe sends a validation hypercall with id `~0`, expects `-EINVAL` to indicate watchdog support, initializes timeout and nowayout, sets stop-on-reboot/unregister, and registers the watchdog. Start sets timeout and asks Xen to create a watchdog id. Ping updates the existing watchdog. Stop sends timeout zero and clears the id. Suspend stops the hypervisor watchdog while preserving the id locally; resume recreates it if it was active.

## Dependencies
The driver depends on Xen domain detection, `HYPERVISOR_sched_op()`, `xen/interface/sched.h`, platform device APIs, and the watchdog core.

## Integration points
Userspace sees a normal watchdog core device. Xen provides the actual reset enforcement, so behavior depends on hypervisor support for `SCHEDOP_watchdog`.

## Risks
`BUG_ON(!err)` in start means an unexpected zero/negative path can panic the kernel if the hypercall contract changes. `get_timeleft()` subtracts current seconds from `wdt_expires` and returns unsigned, so expired or skewed state may underflow. Global state means only one instance is expected. Suspend/resume id preservation is delicate.

## Test/build signals
Build requires Xen and watchdog core. Runtime tests should verify unsupported hypervisor handling, successful start/ping/stop, timeout module parameter handling, get_timeleft behavior near expiry, stop-on-reboot/unregister, and suspend/resume while active.
