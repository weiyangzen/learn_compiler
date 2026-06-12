# Research: sources/linux/drivers/rtc/rtc-max6902.c

## Purpose
This file implements a SPI RTC driver for the Maxim MAX6902. It supports basic time read/write through burst and individual register operations.

## Important APIs and Data Structures
`max6902_get_reg()` and `max6902_set_reg()` implement one-byte SPI register access with the read bit in the MSB. `max6902_read_time()` uses burst read plus a separate century read, while `max6902_set_time()` writes each field individually and toggles write protection. `max6902_rtc_ops` exposes read and set time.

## Control Flow
Probe sets SPI mode 3 and 8-bit words, verifies the seconds register can be read, and registers the RTC. Reads issue burst command `0xbf` for seconds through year, decode BCD fields, then read and apply the BCD century register. Writes convert `tm_year` to full year, clear write protection, write second/minute/hour/date/month/day/year/century fields, and re-enable write protection.

## Dependencies
The driver depends on SPI, RTC core, BCD helpers, and SPI board/device binding through alias `spi:rtc-max6902`.

## Integration Points
It registers as SPI driver `rtc-max6902`. There are no alarms, IRQs, wakeup hooks, range declarations, or NVMEM integration points in this file.

## Risks
`max6902_set_time()` mutates the supplied `struct rtc_time` by adding 1900 to `tm_year`, which is unusual for RTC ops and could surprise callers if the core ever reuses the structure after the call. Individual write helper return values are not checked in `set_time()`. There is no explicit validation for unsupported dates.

## Test and Build Signals
Build requires SPI and RTC. Runtime checks should cover SPI mode 3 operation, burst-read ordering, century register conversion, write-protect behavior, and error propagation for failed SPI transfers.
