# Research: sources/linux/drivers/watchdog/alim1535_wdt.c

## Purpose
This legacy driver supports the ALi M1535 PMU watchdog that uses the ALi 7101 PMU configuration register block. It exposes watchdog control through `/dev/watchdog` and programs timeout fields in PCI configuration space.

## Important APIs/Data Structures
Important routines are `ali_find_watchdog()`, `ali_start()`, `ali_stop()`, `ali_settimer()`, `ali_open()`, `ali_write()`, `ali_ioctl()`, `ali_release()`, and `ali_notify_sys()`. Global state includes `ali_pci`, `ali_timeout_bits`, `ali_lock`, `ali_is_open`, and `ali_expect_release`. `ali_fops`, `ali_miscdev`, and `ali_notifier` implement userspace and shutdown integration.

## Control Flow
Module init scans for an ALi bridge and a 7101 PMU, enables the PCI device, sanitizes watchdog config register `0xCC`, validates and encodes the timeout, registers a reboot notifier, then registers `/dev/watchdog`. Opening starts the watchdog; writes refresh it and optionally arm magic close; ioctls handle support/status/options/keepalive/timeout; release stops only after magic close. Shutdown and module exit stop the watchdog.

## Dependencies
The file depends on PCI config-space access, reboot notifier APIs, spinlocks for hardware register updates, miscdevice registration, user-copy helpers, and legacy watchdog ioctl constants.

## Integration Points
It is selected by `ALIM1535_WDT` and built as `alim1535_wdt.o`. The PCI id table exists for module aliasing, but the file does not register a `pci_driver`; it manually probes so another driver could bind the same PCI ids.

## Risks
Timeout encoding has three ranges with different units and rejects values outside `0 <= t < 18000`, while module init separately normalizes to `1 <= timeout < 18000`. Manual PCI probing and global state make it single-instance. Register `0xCC` bit manipulation is chipset-specific and guarded only by a spinlock.

## Test/Build Signals
Build signals require `CONFIG_ALIM1535_WDT` and PCI support. Runtime signals include finding ALi bridge plus PMU devices, miscdevice registration, correct timeout bit encoding for seconds/minutes/5-minute units, reboot notifier stopping the timer on halt/down, and `WDIOC_SETTIMEOUT` restarting the watchdog.
