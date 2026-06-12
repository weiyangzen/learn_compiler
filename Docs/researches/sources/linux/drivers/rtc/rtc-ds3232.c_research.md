# Research: sources/linux/drivers/rtc/rtc-ds3232.c

## Purpose
This file implements a shared Maxim/Dallas DS3232/DS3234 RTC driver. DS3232 is handled over I2C and DS3234 over SPI, both through regmap, with support for time, alarm1 interrupts, SRAM nvmem, wakeup, and optional temperature hwmon.

## Important APIs and Data Structures
- `struct ds3232` stores device, regmap, IRQ, RTC device, and suspend flag.
- `ds3232_probe()` is the shared core probe for both I2C and SPI front ends.
- `ds3232_rtc_ops` exposes time, alarm, and alarm IRQ operations.
- `ds3232_nvmem_read()` and `ds3232_nvmem_write()` expose 236 bytes of SRAM starting at `0x14`.
- Optional hwmon support reads the temperature register pair as 10-bit signed quarter-degree Celsius values.

## Control Flow
I2C probe creates an 8-bit regmap and calls `ds3232_probe()`. SPI probe creates a regmap with write flag `0x80`, sets SPI mode 3/8-bit words, normalizes DS3234 control/status registers, then calls the same core probe. Core probe clears oscillator/alarm status, disables alarm interrupts, enables INTCN mode, sets wake capability when IRQ exists, registers hwmon, registers RTC, registers nvmem, and requests a threaded IRQ. Time operations bulk-read/write seven BCD registers and handle 12-hour conversion plus the century bit. Alarm programming disables alarm IRQs, clears pending flags, bulk-writes alarm1 registers, and optionally re-enables alarm1. The IRQ handler disables alarm1, clears `A1F`, and reports `RTC_AF | RTC_IRQF`.

## Dependencies
The driver depends on I2C and/or SPI Kconfig availability, regmap, RTC core, BCD helpers, interrupts, PM sleep ops, nvmem, and optional hwmon. Module init registers the enabled bus front ends and unwinds I2C if SPI registration fails.

## Integration Points
Device tree can bind DS3232 through `dallas,ds3232`; SPI binds as `ds3234`. User space can access the RTC, alarm, SRAM nvmem provider `ds3232_sram`, optional hwmon temperature, and wakeup when IRQ is wired.

## Risks
Alarm support is only for alarm1 and requires an IRQ. DS3232 year handling uses the RTC core's `tm_year` convention with a century bit, so validation around 2099/2100 depends on upper layers. SPI probe logs control/status values and rewrites control bits, which can alter board-specific square-wave settings. The IRQ handler always returns `IRQ_HANDLED`, even if no alarm flag was processed.

## Test/Build Signals
Build combinations should cover I2C-only, SPI-only, and both enabled. Runtime signals include clean `ds3232_check_rtc_status()`, no oscillator-discontinuity warning after a valid set, successful nvmem access across 236 bytes, alarm IRQ delivery, wake IRQ suspend/resume behavior, and optional hwmon `temp1_input`.
