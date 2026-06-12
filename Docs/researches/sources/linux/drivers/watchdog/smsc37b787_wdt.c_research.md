# Research: sources/linux/drivers/watchdog/smsc37b787_wdt.c

## Purpose
This legacy driver supports the SMSC 37B787 Super I/O watchdog through manual `/dev/watchdog` miscdevice operations. It configures GPIO pins into watchdog function, controls timeout registers, and implements the classic watchdog ioctl and magic-close protocol.

## Important APIs/data structures
Global state includes `unit`, `timeout`, `timer_enabled`, `expect_close`, `nowayout`, and `io_lock`. Low-level helpers open/close Super I/O config space and read/write control registers. Higher-level helpers include `wb_smsc_wdt_initialize()`, `wb_smsc_wdt_shutdown()`, `wb_smsc_wdt_set_timeout()`, `wb_smsc_wdt_reset_timer()`, and `wb_smsc_wdt_status()`.

## Control flow
Module init reserves I/O ports `0x3f0..0x3f1`, clamps timeout, initializes pin and watchdog registers, registers a reboot notifier, and registers the miscdevice. Open enforces single access, optionally pins the module for nowayout, and enables the watchdog. Write scans for `V` when stoppable and resets the timer. Ioctl handles support/status/options/keepalive/timeout. Release disables only on expected close; otherwise it refreshes the timer.

## Dependencies
The driver depends on Super I/O port access, spinlocks, miscdevice, reboot notifier, watchdog ioctl definitions, delay helpers, and user-copy helpers. Minute-mode support is compiled out by an immediate `#undef SMSC_SUPPORT_MINUTES`.

## Integration points
It registers `/dev/watchdog` directly with minor `WATCHDOG_MINOR`, not through watchdog core. Reboot notifier disables on `SYS_DOWN` or `SYS_HALT`, and module exit shuts hardware down only when `nowayout` is false.

## Risks
The hardware has no platform discovery here beyond fixed I/O ports. The timeout accepts zero in ioctl because it checks `new_timeout < 0`, allowing disable-like behavior despite advertised range. Since it is a legacy miscdevice, it can conflict with watchdog core device 0 or other legacy drivers.

## Test/build signals
Build signals are successful compilation with `compat_ptr_ioctl`, miscdevice, and port I/O. Runtime tests should cover I/O busy errors, init/shutdown register programming, magic close, nowayout module pinning, `WDIOC_SETOPTIONS`, and timeout boundaries including zero.
