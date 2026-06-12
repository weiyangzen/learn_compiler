# Research: sources/linux/drivers/watchdog/advantechwdt.c

## Purpose
This legacy driver exposes Advantech single-board-computer watchdog hardware through `/dev/watchdog`. It programs the watchdog by writing a timeout value to a start I/O port and disables it by reading a stop I/O port.

## Important APIs/Data Structures
Important routines are `advwdt_ping()`, `advwdt_disable()`, `advwdt_set_heartbeat()`, `advwdt_open()`, `advwdt_write()`, `advwdt_ioctl()`, `advwdt_close()`, and the platform probe/remove/shutdown functions. `advwdt_fops` and `advwdt_miscdev` implement the miscdevice interface. Module parameters are `wdt_start`, `wdt_stop`, `timeout`, and `nowayout`.

## Control Flow
`advwdt_init()` registers a synthetic platform device and probes it. Probe reserves the start/stop I/O ports, clamps the timeout to 1 to 63 seconds, and registers `/dev/watchdog`. Open starts the watchdog, writes refresh it and may arm magic close, ioctls report support and handle enable/disable/keepalive/timeout changes, and close disables only if `V` was written when nowayout permits it. Shutdown disables the watchdog on soft shutdown.

## Dependencies
The file depends on platform devices, I/O-port reservation and `outb_p()`/`inb_p()`, miscdevice registration, user-copy helpers, and legacy watchdog ioctl constants.

## Integration Points
It is built by `ADVANTECH_WDT` and claims the global watchdog misc minor. It integrates with watchdog userspace via the legacy file operations rather than `struct watchdog_device`.

## Risks
The board is not auto-detected, so incorrect module port parameters can conflict with other devices. The driver is single-instance global state. Timeout range is hardware-limited to 1-63 seconds. Unexpected close keeps the watchdog running, which is intentional but can surprise tests that close without writing `V`.

## Test/Build Signals
Build coverage requires `CONFIG_ADVANTECH_WDT` with I/O-port support. Runtime signals include successful I/O-region reservation, timeout validation messages for invalid parameters, `WDIOC_SETTIMEOUT` updating the value and pinging hardware, and magic-close semantics around `/dev/watchdog`.
