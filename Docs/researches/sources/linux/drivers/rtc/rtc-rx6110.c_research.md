# Research: sources/linux/drivers/rtc/rtc-rx6110.c

## Purpose
This file implements the Epson RX-6110 SA RTC driver for both SPI and I2C transports. It provides time read and set, initializes reserved/default registers, and reports invalid time when voltage loss is detected.

## Important APIs and Data Structures
`struct rx6110_data` stores the RTC device and regmap. `rx6110_rtc_ops` exposes `read_time` and `set_time`. Transport-specific regmap configs are defined for SPI and I2C, and `rx6110_default_regs` patches required reserved/alarm/timer registers during initialization.

## Control Flow
SPI and I2C probes allocate `rx6110_data`, create the appropriate regmap, set driver data, and call the shared `rx6110_probe()`. Shared probe registers the RTC and calls `rx6110_init()`. Time set validates the year range, stops the clock, bulk-writes BCD time registers, clears VLF, and restarts the clock. Time read checks VLF before bulk-reading time and converting it to `rtc_time`.

## Dependencies
The driver depends on regmap, RTC APIs, BCD helpers, optional SPI master support, optional I2C support, OF matching for SPI, and ACPI matching for I2C.

## Integration Points
Module init explicitly registers SPI first and then I2C, unwinding SPI registration if I2C registration fails. The SPI driver warns if mode, word size, or speed are outside expected RX6110 settings. The I2C driver checks required SMBus byte and block functionality.

## Risks
The weekday conversion uses a bit representation and must remain consistent with hardware expectations. The driver lacks alarm callbacks despite defining alarm registers. The hardware treats every multiple-of-four year as leap, and the comment notes 2100 as a known mismatch. Initialization clears alarm/timer/update flags but preserves VLF.

## Test and Build Signals
Build should be checked with SPI-only, I2C-only, and both transports enabled. Runtime signals include initialization patch success, VLF rejection from `read_time`, correct STOP handling around writes, SPI mode warnings on unsupported settings, and successful module init/unwind paths.
