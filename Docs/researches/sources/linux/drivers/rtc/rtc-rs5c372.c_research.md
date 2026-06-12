# Research: sources/linux/drivers/rtc/rtc-rs5c372.c

## Purpose
This file implements an I2C RTC class driver for Ricoh RS5C372-family devices, including R2025S/D, R2221TL, RS5C372A/B, RV5C386, and RV5C387A variants. It exposes timekeeping, alarm, voltage-loss reporting, oscillator trim, and offset adjustment through Linux RTC operations.

## Important APIs and Data Structures
The central state is `struct rs5c372`, which stores the `i2c_client`, `rtc_device`, chip type, 24-hour mode, SMBus mode, an IRQ capability flag, and a cached register buffer. `enum rtc_type`, `rs5c372_id`, and `rs5c372_of_match` select per-chip behavior. The driver exports `struct rtc_class_ops rs5c372_rtc_ops` with `read_time`, `set_time`, alarm operations, `ioctl`, and offset callbacks.

## Control Flow
Probe checks I2C/SMBus capabilities, allocates state, determines the matched chip type, reads all registers through `rs5c_get_regs()`, detects 12/24-hour mode, and runs oscillator setup if the chip indicates oscillator stop. Time read validates oscillator status bits before converting BCD registers into `rtc_time`; time set writes seven BCD time registers and clears chip-specific warning bits. Alarm programming uses alarm A/week registers, temporarily disables alarm enable, writes minute/hour/day match values, and reenables if requested. Offset paths convert ppb requests to the chip trim register representation.

## Dependencies
The file depends on I2C/SMBus helpers, RTC class APIs, BCD conversion, OF matching, user-copy for ioctl, and optional RTC proc/sysfs interfaces. It does not use regmap; register addressing is handled by `RS5C_ADDR()`.

## Integration Points
`module_i2c_driver(rs5c372_driver)` registers the I2C driver. The RTC core calls `rs5c372_rtc_ops`; optional sysfs files `trim` and `osc` expose oscillator information when RTC sysfs support is enabled. `RTC_VL_READ` and `RTC_VL_CLR` integrate with the RTC voltage-low ioctl interface.

## Risks
The driver relies on cached registers for some paths, so stale cache values are possible if hardware changes between reads. Alarm support is limited to minute/hour with any day and comments note that alarm A may be board-dependent. Chip variants encode oscillator-stop and trim bits differently, making regressions likely if variant logic is simplified. IRQ support is partially modeled through `has_irq`, but probe does not request an IRQ.

## Test and Build Signals
Build coverage is indicated by successful compilation of this standalone I2C module and the presence of `MODULE_DEVICE_TABLE()` entries for I2C and OF. Useful runtime checks are probe register reads, valid `hwclock` read/set cycles, `RTC_VL_READ` behavior after oscillator faults, and offset read/write round trips on each supported variant.
