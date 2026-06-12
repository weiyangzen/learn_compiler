# Research: sources/linux/drivers/watchdog/scx200_wdt.c

## Purpose
This legacy watchdog driver exposes the National Semiconductor SCx200 watchdog through the classic `/dev/watchdog` miscdevice ABI. It programs the SCx200 configuration block directly with port I/O and implements keepalive, magic close, timeout selection, and reboot-notifier shutdown handling without using `struct watchdog_device`.

## Important APIs/data structures
The main state is global: `margin`, `nowayout`, `wdto_restart`, `expect_close`, `open_lock`, and `scx_lock`. Low-level helpers `scx200_wdt_ping()`, `scx200_wdt_enable()`, `scx200_wdt_disable()`, and `scx200_wdt_update_margin()` write SCx200 watchdog registers. The exported user API is `scx200_wdt_fops`, registered as `scx200_wdt_miscdev`, plus `scx200_wdt_notifier`.

## Control flow
Module init checks `scx200_cb_present()`, reserves the SCx200 watchdog I/O window, computes the scaled timeout, disables the hardware, registers a reboot notifier, and registers the miscdevice. Opening `/dev/watchdog` takes `open_lock` and enables the timer. Writes ping the timer and scan for the magic `V` close character. Ioctls return support/status, ping, and set or get `margin`. Release disables the watchdog only if magic close was seen and `nowayout` is false.

## Dependencies
The driver depends on `<linux/scx200.h>` for `scx200_cb_base`, register offsets, and `scx200_cb_present()`, plus `io.h` port primitives, miscdevice, reboot notifier, watchdog ioctl constants, and `uaccess` helpers.

## Integration points
It claims minor `WATCHDOG_MINOR` with name `watchdog`, so it competes with other legacy watchdog miscdevice users. Reboot integration is manual through `register_reboot_notifier()` and only disables on halt or poweroff when allowed.

## Risks
The timeout is only checked for values below 1, so very large `margin` values can overflow `wdto_restart` because it is a `u16`. The implementation is global and single-device only. Unexpected close intentionally leaves the watchdog armed, and direct port I/O requires the SCx200 configuration block to be correctly detected and reserved.

## Test/build signals
Build coverage is indicated by successful compilation of a module using miscdevice, reboot notifier, `compat_ptr_ioctl`, and SCx200 symbols. Runtime smoke tests should cover exclusive open, `WDIOC_SETTIMEOUT`, writes with and without `V`, halt/poweroff notifier behavior, and I/O-region busy failure paths.
