# Research: sources/linux/drivers/rtc/rtc-s5m.c

## Purpose
This file implements an RTC platform driver for Samsung S5M/S2MPS/S2MPG PMIC RTC blocks. It supports timekeeping, alarm0, wake IRQs, per-chip update-register semantics, and an S2MPG10 restart handler when the parent PMIC is the system power controller.

## Important APIs and Data Structures
`struct s5m_rtc_reg_config` describes per-chip register layout, register counts, update register, autoclear mask, and read/write update masks. `struct s5m_rtc_info` stores device, parent PMIC, regmap, RTC device, IRQ, device type, 24-hour mode, and selected register config. `s5m_rtc_ops` exposes time and alarm callbacks.

## Control Flow
Probe obtains the parent PMIC, chooses an existing RTC regmap or creates a dummy-I2C RTC regmap depending on chip type, resolves the alarm IRQ, initializes RTC control registers, allocates/configures the RTC, requests the alarm IRQ and wakeup support when available, optionally registers an S2MPG10 restart handler, and registers the RTC. Time reads may set a read-update bit before bulk-reading registers, then convert PMIC-native fields to `rtc_time`. Time set converts fields, raw-writes them, and triggers the chip-specific write-time update. Alarm set stops the existing alarm, writes alarm registers, triggers alarm update, and starts alarm if requested.

## Dependencies
The driver depends on platform devices, Samsung MFD PMIC core/register definitions, I2C dummy devices for some chips, regmap, RTC APIs, IRQ threading, reboot/sys-off APIs, OF system-power-controller detection, and PM sleep wake IRQ support.

## Integration Points
`module_platform_driver(s5m_rtc_driver)` registers platform IDs for `s5m-rtc`, `s2mpg10-rtc`, `s2mps13-rtc`, `s2mps14-rtc`, and `s2mps15-rtc`. Pending alarm status is read from either the RTC regmap or the parent PMIC regmap depending on device type. Suspend/resume toggles IRQ wake when the device is wake-capable.

## Risks
Each chip has different UDR/AUDR/RUDR behavior; wrong masks can leave time or alarm writes unapplied. `s5m8767_wait_for_udr_update()` has a fixed retry count and no delay, so slow hardware can fail. Alarm enable uses the high bit in multiple time fields and intentionally disables weekday matching. Regmap acquisition differs for S2MPG10 versus older chips, increasing probe-path regression risk.

## Test and Build Signals
Runtime checks should cover each platform ID, initial 24-hour/binary mode setup, read-update handling, set-time UDR completion, alarm start/stop/readback, pending alarm status through the correct regmap, optional no-IRQ feature clearing, wake-from-suspend, and S2MPG10 restart handler registration only when appropriate.
