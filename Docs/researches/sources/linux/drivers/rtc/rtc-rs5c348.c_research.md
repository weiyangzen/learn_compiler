# Research: sources/linux/drivers/rtc/rtc-rs5c348.c

## Purpose
This SPI driver supports the Ricoh RS5C348 RTC. It provides time-only RTC operations with support for both 12-hour and 24-hour hardware modes, oscillator-stop detection, voltage-low warnings, and Y2K century flag handling.

## Important APIs/data structures
`struct rs5c348_plat_data` stores the RTC device pointer and whether the hardware is in 24-hour mode. `rs5c348_rtc_ops` provides read/set time. SPI command macros encode single and burst read/write commands.

## Control flow
Probe allocates platform data, validates the device by reading the seconds register and ensuring bit 7 is clear, logs SPI clock speed, reads control register 1 to detect 24-hour mode, allocates the RTC, and registers it. Time reads check control register 2 for voltage-low and oscillator-stop flags, perform dummy transfers before a burst read to allow carry settling, decode BCD fields, convert 12-hour PM fields if needed, and apply the month Y2K bit to the year. Time sets clear XSTP if present, perform dummy reads before the burst write, encode all fields including 12/24-hour representation and Y2K bit, write in one SPI transfer, then delay for Tcsr.

## Dependencies
The driver depends on SPI, RTC core, BCD helpers, delay helpers, and device platform data storage. It does not use regmap, alarms, IRQs, or OF matching.

## Integration points
The SPI driver name and module alias are `rtc-rs5c348`. Board setup is expected to provide SPI mode characteristics described in the file header. The RTC core sees only read/set time operations.

## Risks
Correct SPI mode and active-high chip select are platform requirements not enforced by the driver. Dummy transfer timing before reading/writing seconds is required to avoid carry inconsistency. 12-hour conversion is delicate around midnight and noon. Voltage-low only warns; oscillator-stop rejects reads. Probe's seconds-register bit check is a strict device detection heuristic.

## Test/build signals
Build coverage requires SPI and RTC support. Runtime signals include probe detection, 24-hour mode detection, oscillator-stop rejection, voltage-low warning, read/write round trips in 12-hour and 24-hour modes, and correct year-century behavior through the Y2K month bit.
