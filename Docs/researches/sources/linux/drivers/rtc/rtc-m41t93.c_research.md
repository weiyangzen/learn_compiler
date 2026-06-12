# Research: sources/linux/drivers/rtc/rtc-m41t93.c

## Purpose
This file implements a SPI RTC driver for the ST M41T93. It provides RTC time read/write support and handles oscillator failure, halt-update, battery-low, and century encoding bits.

## Important APIs and Data Structures
The driver is organized around SPI helper `m41t93_set_reg()` and RTC class operations `m41t93_get_time()` and `m41t93_set_time()`. Register definitions cover subsecond through year fields, alarm-hour halt bit, and flags. There is no private state beyond the SPI device and RTC device pointer.

## Control Flow
Probe configures SPI for 8-bit words, performs a sanity read of the weekday register, and registers the RTC device. Reads first clear HT if set, check OF and BL flags, then perform a block read starting at register 0. BCD fields are decoded into `struct rtc_time`, with the century bits taken from the hour register. Writes reject dates before 2000, clear or recover OF if possible, prepare a write command plus eight BCD data bytes, encode the century bits, and write the block.

## Dependencies
The driver depends on the SPI subsystem, RTC core, BCD helpers, and platform SPI device matching by alias `spi:rtc-m41t93`.

## Integration Points
It binds as a `spi_driver` named `rtc-m41t93`. The RTC core sees only read and set time operations; there is no alarm, NVMEM, or IRQ support in this file.

## Risks
When OF remains set, `read_time` returns `-EINVAL` even though it decodes the time fields, signaling that the value should not be trusted. `m41t93_set_time()` attempts oscillator kickstart but does not fully validate each SPI write helper return in that recovery block. Century encoding assumes supported dates are 2000 and later.

## Test and Build Signals
Build requires SPI and RTC core support. Runtime checks should cover probe detection, SPI mode compatibility from board setup, handling of OF/HT/BL flags, date rejection before 2000, and correct century round-trips around 2099/2100 if hardware supports them.
