# Research: sources/linux/drivers/rtc/rtc-ds1307.c

## Purpose
`rtc-ds1307.c` is a multi-chip I2C RTC driver for DS1307-compatible devices and related Maxim, ST, Microchip, Epson, Intersil, and Pericom variants. Beyond timekeeping, it supports variant-specific alarms, NVRAM, trickle chargers, M41T calibration, DS3231 temperature/clock outputs, and DS1388 watchdog registration.

## Important APIs/Data Structures
`enum ds_type` identifies supported chips. `struct ds1307` stores type, device, regmap, name, RTC device, and optional clock hardware. `struct chip_desc` declares per-chip alarm support, NVRAM range, register offset, century bits, backup square-wave bits, IRQ handler, RTC ops, trickle charger register/setup, and charge defaults. `ds13xx_rtc_ops`, `rx8130_rtc_ops`, `mcp794xx_rtc_ops`, and `m41txx_rtc_ops` select per-family behavior.

## Control Flow
Probe creates an I2C regmap, determines chip type from OF or I2C id, evaluates IRQ/wakeup/trickle configuration, performs variant initialization such as oscillator enable, fault clearing, 24-hour conversion, VBAT enable, and control register setup, then allocates the RTC. It requests alarm IRQs when available, assigns variant RTC ops, adds M41T frequency-test sysfs if needed, registers the RTC, and then registers optional NVRAM, hwmon, clocks, and watchdog. Time read/write paths bulk-transfer date registers, reject oscillator-failure states, convert BCD fields, handle century bits, and clear variant fault bits when setting time.

## Dependencies
The driver depends on I2C, regmap, RTC core, device properties, OF/I2C ids, BCD helpers, optional hwmon, optional common clock framework, optional watchdog core, and RTC nvmem helpers.

## Integration Points
It binds many compatibles such as `dallas,ds1307`, `maxim,ds3231`, `st,m41t11`, `microchip,mcp7941x`, and `epson,rx8130`. Device-tree properties control wakeup-source, trickle charging, auxiliary charging, and optional DS3231 clock output names. Userspace may see RTC, NVRAM, hwmon temperature, clock providers, and watchdog devices from one chip.

## Risks
This file multiplexes many subtly different chips; incorrect `chip_desc` metadata can break alarm, century, NVRAM, or offset handling. Some chips have no hardware identity, so board data must be correct. IRQ and square-wave output can share pins, especially DS3231. Wakeup-source without an IRQ exposes wakealarm but disables update interrupts. Trickle charger settings are electrical and depend on accurate board properties.

## Test/Build Signals
Build should exercise configurations with hwmon, common clock, watchdog, century support, and plain RTC-only builds. Runtime tests should cover each matched family: oscillator-failure rejection, 24-hour conversion, alarm IRQ oneshot behavior, wakeup-source handling, NVRAM read/write, DS3231 temperature and clocks, M41T offset/frequency-test, RX8130 voltage-loss clearing, MCP794xx weekday alarm calculation, and DS1388 watchdog registration.
