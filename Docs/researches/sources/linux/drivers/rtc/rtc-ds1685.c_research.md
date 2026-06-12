# Research: sources/linux/drivers/rtc/rtc-ds1685.c

## Purpose
This file implements a platform RTC driver for the Dallas/Maxim DS1685/DS1687 and related DS17x85/DS17x87/DS1689-family chips. It handles normal RTC time/alarm operations, banked NVRAM, sysfs/proc diagnostics, extended power-management interrupts, and an exported poweroff helper.

## Important APIs and Data Structures
- The driver uses `struct ds1685_priv` and platform data from `<linux/rtc/ds1685.h>` for access mode, BCD/bin mode, register step, callbacks, and device state.
- Direct and indirect register access are abstracted by function pointers `rtc->read` and `rtc->write`.
- `ds1685_rtc_ops` exposes proc, time, alarm, and alarm IRQ methods.
- `ds1685_nvram_read()` and `ds1685_nvram_write()` register banked NVRAM via nvmem.
- Sysfs group `misc` exposes `battery`, `auxbatt`, and `serial`.
- `ds1685_rtc_poweroff()` is exported for platform poweroff integration.

## Control Flow
Probe requires platform data, maps either one direct register resource or address/data resources for indirect access, installs platform callbacks, configures oscillator/countdown state, enters bank 1 for extended setup, selects BCD or binary mode, disables DST, forces 24-hour mode with hour conversion if needed, checks battery flags, clears normal and extended interrupt enables/flags, re-enables kickstart support, allocates the RTC, requests a threaded IRQ if available, adds sysfs and nvmem, and registers the device. Time and alarm operations use `ds1685_rtc_begin_data_access()` and `ds1685_rtc_end_data_access()` to set the SET bit, switch banks, wait for INCR to clear, and restore bank 0. The IRQ handler reads control B/C to classify periodic, alarm, and update interrupts, or dispatches extended kickstart/wakeup/RAM-clear events to platform callbacks.

## Dependencies
The file depends on RTC core locking, platform resources, memory-mapped I/O, BCD helpers, workqueue/delay helpers, optional procfs, nvmem, and the DS1685 platform header for register definitions and platform data. Variant behavior is gated by Kconfig symbols such as `CONFIG_RTC_DRV_DS1685` and `CONFIG_RTC_DRV_DS1689`.

## Integration Points
Board code must provide `struct ds1685_rtc_platform_data`. Optional callbacks support pre-poweroff, wake alarm, and post-RAM-clear handling. The driver can power off the system by setting the PAB bit when auxiliary battery conditions allow. User space sees RTC class operations, nvmem, `/proc/driver/rtc` diagnostics when procfs is enabled, and sysfs misc attributes.

## Risks
The driver is sensitive to bank switching and shared register side effects; missing a return to bank 0 can corrupt NVRAM accesses. Extended IRQ paths sleep in the threaded handler and can trigger platform poweroff. The NVRAM write loop for bank0 writes `NVRAM_BANK0_BASE` without adding `pos` in one path, which is a code area worth review. Platform data is mandatory, limiting DT-only instantiation. Time range is restricted to 2000-2099 because leap-year behavior around century boundaries is unreliable.

## Test/Build Signals
Build coverage needs the selected DS1685-family Kconfig variant and the platform header. Runtime validation should include direct and indirect access variants, BCD and binary mode, IRQ and no-IRQ cases, sysfs `misc/*`, nvmem reads/writes across bank boundaries, alarm delivery, and poweroff/kickstart behavior only on hardware where those pins are wired.
