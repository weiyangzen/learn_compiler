# Research: sources/linux/drivers/rtc/rtc-ep93xx.c

## Purpose
This file implements the RTC driver for Cirrus Logic EP93XX processors. It exposes the SoC seconds counter as an RTC and reports software compensation settings through procfs and read-only sysfs files.

## Important APIs and Data Structures
- `struct ep93xx_rtc` stores the mapped MMIO base.
- `ep93xx_rtc_ops` provides `.read_time`, `.set_time`, and `.proc`.
- `ep93xx_rtc_get_swcomp()` decodes preload and delete fields from `EP93XX_RTC_SWCOMP`.
- Sysfs attributes `comp_preload` and `comp_delete` expose compensation fields.

## Control Flow
Probe allocates state, maps resource 0, stores platform data, allocates an RTC, assigns ops, sets `range_max` to `U32_MAX`, adds the compensation sysfs group, and registers the RTC. Reads load `EP93XX_RTC_DATA` and convert seconds to `rtc_time`. Sets convert `rtc_time` to seconds and write `secs + 1` to `EP93XX_RTC_LOAD`.

## Dependencies
The driver depends on platform MMIO resources, RTC core, OF matching, and standard I/O helpers. It does not request IRQs or implement alarms despite defining match/control register constants.

## Integration Points
It binds as `ep93xx-rtc` or via `cirrus,ep9301-rtc`. User space receives `/dev/rtc*`, `/proc/driver/rtc` compensation lines, and sysfs read-only compensation attributes attached to the RTC device.

## Risks
The `secs + 1` load behavior is hardware-specific and must be preserved. Alarm/match interrupt registers are unused, so platforms expecting alarm wakeups need another implementation. Compensation attributes are read-only; calibration changes cannot be made through this driver.

## Test/Build Signals
Build with EP93XX RTC support and an MMIO resource. Runtime checks should verify monotonically changing `DATA`, correct load behavior after setting time, and readable `comp_preload`/`comp_delete` sysfs entries.
