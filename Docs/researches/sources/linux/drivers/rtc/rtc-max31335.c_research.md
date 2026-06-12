# Research: sources/linux/drivers/rtc/rtc-max31335.c

## Purpose
This file implements an I2C RTC driver for Analog Devices/Maxim MAX31331 and MAX31335 chips. It supports RTC time, alarm 1 IRQs, NVMEM-backed RAM, optional temperature hwmon, optional trickle charger configuration, and optional clock-output provider support.

## Important APIs and Data Structures
`struct chip_desc` captures per-chip register locations for time, alarm, interrupt, RAM, temperature, trickle, and clock-output registers. `struct max31335_data` stores regmap, RTC device, clock-output state, input clock, chip descriptor, and IRQ. `max31335_rtc_ops` implements RTC class methods. Additional interfaces are `max31335_clkout_ops`, NVMEM callbacks, and optional hwmon ops.

## Control Flow
Probe allocates state, creates an I2C regmap with volatile time/status/temp registers, selects the chip descriptor from match data, allocates the RTC, sets range 2000-2199 and one-day alarm offset max, registers or disables clkout depending on `#clock-cells`, requests a threaded IRQ if present, clears alarm support if no IRQ exists, registers NVMEM, optionally registers hwmon for chips with temperature registers, applies trickle charger properties, and registers the RTC. Time and alarm operations bulk-read/write BCD registers. IRQ handling locks RTC ops, checks and clears A1F, then reports `RTC_AF`.

## Dependencies
The driver depends on I2C, regmap, RTC core, OF matching, common clock framework, NVMEM through RTC helpers, optional hwmon, bitfield helpers, and firmware properties for trickle charger and clock provider behavior.

## Integration Points
OF compatibles are `adi,max31331` and `adi,max31335`, with matching I2C IDs. `#clock-cells` controls whether the clock output is exported; otherwise the clock output enable bit is cleared. Trickle charging uses `aux-voltage-chargeable`, `trickle-resistor-ohms`, and `adi,tc-diode`. MAX31335 exposes temperature through hwmon when available.

## Risks
The source defines `MAX31335_MONTH` and `MAX31335_YEAR` both as `0x0F`, although operational code uses chip descriptors rather than those names for bulk time access. `max31335_nvmem_cfg` is a static mutable config whose `priv` is assigned during probe, which could be risky for multiple instances. Alarm support is cleared entirely when no IRQ is present. The alarm year infers century from current time rather than an alarm century bit.

## Test and Build Signals
Build variants should include RTC, I2C, regmap, common clock, NVMEM, OF, and optionally hwmon. Runtime validation should cover both chip descriptors, IRQ and no-IRQ feature flags, clkout rate/enable operations, NVMEM RAM access, hwmon temperature scaling, trickle charger property parsing, and alarm flag clearing.
