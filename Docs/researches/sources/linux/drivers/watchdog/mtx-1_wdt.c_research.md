# Research: sources/linux/drivers/watchdog/mtx-1_wdt.c

## Purpose
This file implements a legacy miscdevice watchdog driver for the MTX-1 board, where watchdog servicing is done by toggling a GPIO at a fixed timer interval. It provides `/dev/watchdog` operations rather than watchdog-core registration.

## Important APIs/data structures
The global `mtx1_wdt_device` object stores a completion, spinlock, running and queue flags, a kernel timer, default tick budget, open-state bit, GPIO descriptor, and current GPIO state. `mtx1_wdt_fops` implements open, write, ioctl, and release for `WATCHDOG_MINOR`. `mtx1_wdt_misc` registers the device as `watchdog`.

## Control flow
Probe obtains the GPIO, initializes locking, completion, timer, and default countdown, registers the miscdevice, then starts background GPIO toggling. The timer handler decrements `ticks` while running, toggles the GPIO, reschedules itself while queued and ticks remain, or completes shutdown. User writes and `WDIOC_KEEPALIVE` reset the countdown. `WDIOC_SETOPTIONS` starts or stops the timer. Remove clears the queue and waits for timer completion before deregistering.

## Dependencies
The driver depends on platform-device binding by name `mtx1-wdt`, GPIO descriptor APIs, kernel timers, completions, spinlocks, miscdevice registration, watchdog ioctl constants, and uaccess helpers.

## Integration points
Userspace integrates via `/dev/watchdog` and standard watchdog ioctls. The hardware integration is a single platform-provided GPIO line. The driver self-pings before first userspace open, matching the board-specific requirement described in the header comment.

## Risks
There is no watchdog-core nowayout handling, timeout setting, or magic-close behavior. The global state supports only one device instance. Timer and remove coordination is subtle; the source itself notes an unlocked queue test. `ticks` is global and in jiffies units, but ioctl timeout APIs do not expose a configurable seconds value.

## Test/build signals
Build signals are GPIO, timer, miscdevice, and watchdog ioctl dependencies. Runtime signals include successful GPIO request, misc registration on `WATCHDOG_MINOR`, GPIO toggling every five seconds, keepalive resetting `ticks`, and clean remove without a stuck completion wait.
