# Research: sources/linux/drivers/rtc/rtc-max8997.c

## Purpose
This file implements the RTC driver for the Maxim MAX8997 PMIC. It supports timekeeping, alarm1 programming, alarm IRQ handling, wakeup enablement, and optional WTSR/SMPL PMIC reset features controlled by module parameters.

## Important APIs and Data Structures
`struct max8997_rtc_info` stores the device, parent MAX8997, RTC I2C client, RTC device, mutex, virtual IRQ, and 24-hour mode flag. `max8997_rtc_data_to_tm()` and `max8997_rtc_tm_to_data()` convert between hardware fields and `rtc_time`. `max8997_rtc_ops` exposes time, alarm, and alarm IRQ enable operations. Module parameters `wtsr_en` and `smpl_en` gate reset-related feature setup.

## Control Flow
Probe initializes control registers for binary and 24-hour mode, enables WTSR and SMPL, marks wakeup-capable, registers the RTC, maps the RTCA1 IRQ through the parent IRQ domain, and requests it. Time and alarm operations are serialized by a mutex. Writes must call `max8997_rtc_set_update_reg()`, which writes the update bit and sleeps at least 20 ms. Alarm stop clears enable bits embedded in alarm fields; alarm start sets enable bits for selected fields. Shutdown disables WTSR and SMPL.

## Dependencies
The driver depends on MAX8997 MFD private headers, parent IRQ domain, I2C register helpers, RTC core, mutexes, delays, platform IDs, and module parameters.

## Integration Points
It binds to platform ID `max8997-rtc`. Alarm IRQ mapping uses `MAX8997_PMICIRQ_RTCA1`. WTSR and SMPL are PMIC-level power/reset integrations, not RTC core features, and are disabled at shutdown.

## Risks
The control setup comments mention binary mode while conversion functions treat register fields as raw binary values with embedded enable bits; this must match hardware mode. `max8997_rtc_tm_to_data()` rejects pre-2000 years and clamps year values at 2000 for invalid input before returning `-EINVAL`. The IRQ handler only reports the event and relies on other paths for alarm state management. Verbose `dev_info()` in alarm paths may be noisy.

## Test and Build Signals
Build requires MAX8997 MFD, IRQ domain, platform, and RTC support. Runtime validation should include update-register delays, alarm enable-bit embedding, RTCA1 virtual IRQ mapping, WTSR/SMPL module parameter behavior, shutdown cleanup, and year rejection before 2000.
