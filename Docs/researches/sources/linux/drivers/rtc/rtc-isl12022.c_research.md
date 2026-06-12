# Research: sources/linux/drivers/rtc/rtc-isl12022.c

## Purpose
This file implements an I2C RTC driver for the Renesas/Intersil ISL12022. It supports time, full alarm-register matching, IRQ-driven alarms, voltage-low reporting, optional 32 kHz clock output, configurable battery trip levels, and optional temperature hwmon.

## Important APIs and Data Structures
- `struct isl12022` stores RTC, regmap, IRQ number, and software IRQ-enabled state.
- `isl12022_rtc_ops` exposes ioctl, time, alarm, and alarm IRQ operations.
- `isl12022_hwmon_register()` enables and exposes the temperature sensor.
- `isl12022_register_clock()` optionally registers a fixed 32768 Hz clock provider.
- `isl12022_set_trip_levels()` programs VB85/VB75 battery thresholds from device properties.

## Control Flow
Probe validates I2C, allocates state, initializes regmap, registers or disables the clock output, programs battery trip levels, registers hwmon, allocates RTC, assigns 2000-2099 range, sets up IRQ when available, and registers the RTC. Time reads bulk-read RTC/control registers and decode BCD fields. Time set enables `WRTC` and bulk-writes BCD time fields in 24-hour mode. Alarm set first reads current time; if disabled or in the past, it writes disabled alarm fields. Otherwise it writes a nonmatching weekday as a guard, then bulk-writes all alarm fields with enable bits. The IRQ handler checks `SR_ALM` and reports `RTC_AF | RTC_IRQF`; automatic reset is configured during IRQ setup.

## Dependencies
The driver depends on I2C, regmap, RTC core, BCD helpers, bitfield helpers, user-copy for voltage ioctl, optional hwmon, optional common-clock APIs, and OF/I2C matching.

## Integration Points
It binds to `isil,isl12022` and a backward-compatible `isl,isl12022`. User space gets RTC/alarm operations, `RTC_VL_READ`, optional hwmon temperature, and an optional fixed-rate OF clock provider when `#clock-cells` is present.

## Risks
The hardware lacks a general alarm enable bit, so the driver relies on per-field enable bits and a weekday guard to avoid false matches while programming. `alarm_irq_enable()` only enables/disables the Linux IRQ line and tracks state; it does not change hardware alarm registers. If no `#clock-cells` property exists, the driver disables F_OUT to save battery. Temperature conversion assumes the documented half-Kelvin format.

## Test/Build Signals
Build with ISL12022 RTC support, regmap, and optional HWMON/COMMON_CLK. Runtime checks should validate 2000-2099 time range, `WRTC` writes, alarm programming for future/past times, IRQ enable/disable state, voltage-low ioctl bits, battery trip property programming, temperature hwmon, and optional 32768 Hz clock output.
