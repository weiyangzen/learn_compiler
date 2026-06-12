# Research: sources/linux/drivers/rtc/rtc-max8998.c

## Purpose
This file implements the RTC driver for Maxim MAX8998 and LP3974 PMIC RTC blocks. It supports BCD timekeeping, alarm0 programming, optional alarm IRQs, and an LP3974-specific slow-update workaround.

## Important APIs and Data Structures
`struct max8998_rtc_info` stores the device, parent PMIC, RTC I2C client, RTC device, IRQ, and `lp3974_bug_workaround` flag. `max8998_data_to_tm()` and `max8998_tm_to_data()` convert eight time/alarm fields. `max8998_rtc_ops` exposes time, alarm, and alarm IRQ enable operations.

## Control Flow
Probe obtains parent MFD data, registers the RTC, optionally maps and requests alarm0 IRQ from the parent IRQ domain, logs the chip name, and enables the LP3974 workaround when platform data requests `rtc_delay`. Time reads/writes bulk-read or bulk-write eight registers. Alarm setup disables alarm0, writes alarm fields, sleeps if the workaround is active, then starts alarm0 if requested. The workaround also changes the alarm enable mask from `0x77` to `0x57` to avoid the month field bug.

## Dependencies
The driver depends on MAX8998 MFD helpers/private headers, I2C, IRQ domains, platform IDs, RTC core, BCD helpers, and optional platform data.

## Integration Points
It binds to `max8998-rtc` and `lp3974-rtc` platform IDs. Alarm support is optional; if no parent IRQ domain exists or mapping fails, RTC time still registers without alarm IRQ request.

## Risks
`max8998_tm_to_data()` writes `tm_mon` directly rather than `tm_mon + 1`, mirroring the existing code but requiring hardware-specific validation. Alarm feature bits are not cleared when IRQ setup is unavailable. LP3974 workaround sleeps for two seconds after RTC writes, making operations very slow. No explicit RTC range is assigned.

## Test and Build Signals
Build requires MAX8998 MFD, I2C, IRQ domain, platform, and RTC support. Runtime checks should cover both platform IDs, no-IRQ behavior, BCD conversions, LP3974 delay and alarm mask behavior, alarm0 status reporting, and IRQ-delivered `RTC_AF`.
