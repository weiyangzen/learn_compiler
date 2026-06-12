# Research: sources/linux/drivers/rtc/rtc-ds1343.c

## Purpose
`rtc-ds1343.c` supports Dallas/Maxim DS1343 and DS1344 SPI RTCs. It provides timekeeping, alarm 0 interrupts, NVRAM export, sysfs controls for glitch filtering and trickle charger status, and wake IRQ integration.

## Important APIs/Data Structures
`struct ds1343_priv` stores the RTC device, SPI regmap, and IRQ number. Register macros define time, two alarms, control/status, trickle charger, and 96-byte NVRAM space. `ds1343_rtc_ops` implements time, alarm, and alarm IRQ enable methods. Sysfs attributes are grouped in `ds1343_attr_group`.

## Control Flow
Probe forces SPI mode 3, toggles `SPI_CS_HIGH`, sets 8-bit words, initializes a regmap with write flag `0x80`, verifies register access, enables interrupt-control mode, starts the oscillator, disables both alarm IRQs, clears status flags, allocates the RTC, adds sysfs attributes, registers the RTC, registers NVRAM, and optionally requests a threaded IRQ with wake support. Time read/write bulk-transfer seven BCD registers. Alarm operations require a valid IRQ, disable alarm 0 before programming, write second/minute/hour/day fields, and re-enable if requested. The threaded IRQ clears alarm flag 0, reports `RTC_AF`, and disables alarm 0.

## Dependencies
The driver depends on SPI, regmap, RTC core, BCD helpers, threaded IRQs, PM wake IRQ helpers, sysfs attributes, and RTC nvmem registration.

## Integration Points
It binds SPI ids `ds1343` and `ds1344`. Userspace gets the RTC device, `glitch_filter` read/write sysfs attribute, read-only `trickle_charger` attribute, and an RTC nvmem provider named `ds1343-`.

## Risks
The probe code mutates SPI mode and chip-select polarity, which must match board wiring. Alarm APIs return `-EINVAL` without an IRQ even though the chip has alarm registers. Glitch-filter sysfs parsing accepts exact leading strings and writes directly to control bits. Interrupt handling uses the RTC lock around regmap transactions.

## Test/Build Signals
Build should include SPI, regmap, RTC, PM sleep, IRQ, sysfs, and nvmem. Runtime checks should validate SPI setup, oscillator/status initialization, time round trips, sysfs glitch filter toggling, NVRAM access, alarm IRQ delivery and wake enablement, and correct behavior when no IRQ is provided.
