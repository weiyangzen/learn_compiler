# Research: sources/linux/drivers/rtc/rtc-m41t94.c

## Purpose
This file implements a simple SPI RTC driver for the ST M41T94. It supports RTC time read/write with halt/stop-bit clearing and century-bit handling.

## Important APIs and Data Structures
The important entry points are `m41t94_read_time()` and `m41t94_set_time()` in `m41t94_rtc_ops`. Register definitions cover seconds through year plus the halt register. Time is represented in BCD fields and the hour register carries century enable/century bits.

## Control Flow
Probe sets `bits_per_word` to 8, performs a seconds-register read to verify the device, and registers the RTC. Reads clear the halt-update bit and stop bit when present, then read each time register through `spi_w8r8()`, decoding BCD and applying century bits. Writes build a command buffer starting at seconds, encode all calendar fields as BCD, set the century-enable bit, optionally set the century bit for years 2000 and later, and write the block over SPI.

## Dependencies
The driver depends on SPI, RTC core, BCD helpers, module SPI registration, and board-provided SPI device binding through `spi:rtc-m41t94`.

## Integration Points
It registers as SPI driver `rtc-m41t94` and exposes only the RTC class time operations. There is no IRQ, alarm, wakeup, or NVMEM integration in this source file.

## Risks
Read paths call `spi_w8r8()` repeatedly and do not check each individual return before BCD conversion after the initial halt/stop reads, so communication errors during later fields could be misdecoded. The year conversion is tied to M41T94 century-bit semantics. There is no explicit range limit or alarm feature clearing.

## Test and Build Signals
Build coverage requires SPI and RTC. Runtime signals include successful probe read, clearing halt/stop bits on first read, correct BCD conversions, and year behavior across the 1999/2000 boundary represented by `tm_year`.
