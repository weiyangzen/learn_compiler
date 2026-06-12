# Research: sources/linux/drivers/watchdog/wafer5823wdt.c

## Purpose
This legacy driver supports the ICP Wafer 5823 single-board computer watchdog. It exposes `/dev/watchdog` via miscdevice and controls the board with fixed, module-configurable I/O ports for start and stop/ping behavior.

## Important APIs/data structures
Global state includes `wafwdt_is_open`, `expect_close`, `wafwdt_lock`, `wdt_stop`, `wdt_start`, `timeout`, and `nowayout`. Hardware helpers are `wafwdt_ping()`, `wafwdt_start()`, and `wafwdt_stop()`. User operations are in `wafwdt_fops`, with reboot handling through `wafwdt_notifier`.

## Control flow
Module init validates timeout, reserves stop and start I/O ports, registers the reboot notifier, and registers the miscdevice. Open enforces exclusive access and starts the watchdog. Writes scan for magic close if stoppable and ping by reading stop then start. Ioctl handles support, status, options, keepalive, and timeout changes. Close stops only when magic close was seen; otherwise it pings and leaves hardware running.

## Dependencies
The driver depends on fixed ISA-style port I/O, spinlocks for ping serialization, miscdevice, reboot notifier, watchdog ioctl constants, and user-copy helpers.

## Integration points
It owns `WATCHDOG_MINOR` directly. Port addresses are module globals rather than platform resources, matching the source comment that there is no sane board probe.

## Risks
No board detection is performed, so wrong port parameters can touch unrelated hardware. `nowayout` only affects magic-close scanning; direct ioctl disable remains available in this legacy implementation. Start/stop ports may be equal, and the init path handles that specially.

## Test/build signals
Build should cover miscdevice and `compat_ptr_ioctl`. Runtime tests should cover port reservation for same and different ports, timeout bounds, start/stop/ping port cycles, magic close, unexpected close, ioctl options, and reboot notifier shutdown.
