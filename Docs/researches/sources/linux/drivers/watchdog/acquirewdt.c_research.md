# Research: sources/linux/drivers/watchdog/acquirewdt.c

## Purpose
This legacy driver exposes the Acquire single-board-computer watchdog through `/dev/watchdog`. The hardware is controlled by reading two I/O ports: one port starts or refreshes the watchdog, and another stops it.

## Important APIs/Data Structures
Important entry points are `acq_open()`, `acq_write()`, `acq_ioctl()`, `acq_close()`, `acq_probe()`, `acq_remove()`, and `acq_shutdown()`. `acq_fops` backs the watchdog miscdevice at `WATCHDOG_MINOR`. Module parameters `wdt_start`, `wdt_stop`, and `nowayout` control the I/O ports and close policy. Global state tracks a single opener with `acq_is_open` and magic-close state with `expect_close`.

## Control Flow
`acq_init()` creates a synthetic platform device and probes `acq_probe()`, which requests the configured I/O regions and registers the miscdevice. Opening `/dev/watchdog` starts the watchdog via `acq_keepalive()`. Writes refresh it and optionally record magic character `V`. Ioctls expose support, enable/disable, keepalive, and timeout reporting. Close stops the device only after magic close; otherwise it refreshes the watchdog and logs a critical warning. Shutdown stops the watchdog.

## Dependencies
The driver depends on x86-style I/O-port access (`inb_p()`), the platform device/driver framework, miscdevice registration, legacy watchdog ioctls, and user-copy helpers.

## Integration Points
It integrates with userspace through `/dev/watchdog` rather than the modern watchdog core. The platform registration is self-contained because the board cannot be probed reliably. Kconfig `ACQUIRE_WDT` and the Makefile mapping build this file as `acquirewdt`.

## Risks
There is no way to read or program the actual hardware timeout, so `WDIOC_GETTIMEOUT` returns `0`. Wrong `wdt_start` or `wdt_stop` values can touch unrelated I/O ports. `nowayout` keeps the module referenced once opened. The driver uses process-global state and supports only one watchdog instance.

## Test/Build Signals
Build coverage requires `CONFIG_ACQUIRE_WDT` on x86. Runtime signals include successful I/O-region reservation, miscdevice registration, `WDIOC_KEEPALIVE` causing a start-port read, `WDIOS_DISABLECARD` causing a stop-port read, magic close stopping the timer, and unexpected close leaving the watchdog active.
