# Research: sources/linux/drivers/rtc/rtc-max77686.c

## Purpose
This file implements the RTC driver for Maxim MAX77686-family PMIC RTC blocks, including MAX77686, MAX77802, MAX77620, and MAX77714. It supports timekeeping, alarm 1 programming, alarm IRQ handling, wakeup, and model-specific register/IRQ layouts.

## Important APIs and Data Structures
`struct max77686_rtc_driver_data` captures model-specific delay, masks, register map, alarm-enable style, RTC I2C address, IRQ source, pending-status register, IRQ chip, and regmap config. `struct max77686_rtc_info` stores device, RTC device, mutex, parent and RTC regmaps, IRQ chip data, and IRQ numbers. Logical register offsets are mapped through `max77686_map` or `max77802_map`. `max77686_rtc_ops` exposes RTC class operations.

## Control Flow
Probe selects platform ID data, initializes the RTC regmap, possibly creates an ancillary I2C RTC client, adds a regmap IRQ chip, initializes RTC control registers, marks the device wake-capable, registers the RTC, maps the virtual alarm IRQ, and requests it. Time reads issue a read-update command, bulk-read logical time registers, and decode fields. Writes encode time fields, bulk-write, then issue a write-update command. Alarm start/stop differs by model: MAX77802-style devices use a dedicated alarm-enable register, while others set or clear enable bits embedded in alarm fields.

## Dependencies
The driver depends on MFD parent data, I2C ancillary devices, regmap and regmap-irq, IRQ domains, platform IDs, RTC core, mutexes, and PM sleep support.

## Integration Points
It binds to platform IDs `max77686-rtc`, `max77802-rtc`, `max77620-rtc`, and `max77714-rtc`. Some models use a separate RTC I2C address, while MAX77802 shares the parent regmap. For suspend, the parent IRQ may be disabled when it is shared and I2C-backed, while the virtual alarm IRQ is configured as a wake source.

## Risks
The model table is the critical integration surface; an incorrect map or delay can break all register access. MAX77714 has no supported alarm pending status register, so pending state may remain unavailable. The driver uses manual `request_threaded_irq()`/`free_irq()` rather than devm for the virtual IRQ. Year handling differs between embedded-enable and dedicated-enable models.

## Test and Build Signals
Build requires the relevant MAX77686 MFD headers, regmap IRQ support, I2C, platform drivers, RTC, and PM for suspend paths. Runtime validation should cover each platform ID, ancillary I2C creation, read/write update delays, alarm enable register styles, regmap IRQ teardown, wake-from-suspend, and 2000-era year conversions.
