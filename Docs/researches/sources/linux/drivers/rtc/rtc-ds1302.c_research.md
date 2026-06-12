# Research: sources/linux/drivers/rtc/rtc-ds1302.c

## Purpose
`rtc-ds1302.c` supports the Dallas DS1302 RTC over SPI/3-wire-compatible transport. It exposes basic clock burst read and write operations through the RTC framework.

## Important APIs/Data Structures
The driver uses DS1302 register and command macros for read/write, control, clock burst, and time fields. There is no private state beyond storing the `spi_device` as driver data. `ds1302_rtc_ops` contains `read_time` and `set_time`.

## Control Flow
Probe validates SPI settings: 8-bit words, max 2 MHz, and no CPHA. It reads the control register twice if needed to detect invalid values, enables write protection if the control register is zero, verifies the chip responds, stores driver data, and registers the RTC. Setting time first clears write protection, then writes the clock burst from seconds through year plus a final write-disable byte. Reading time issues a clock burst read and decodes the returned BCD fields as year 2000-2099.

## Dependencies
The file depends on the SPI core, RTC framework, BCD helpers, OF matching for `maxim,ds1302`, and SPI device id `ds1302`.

## Integration Points
It registers SPI driver `rtc-ds1302`. Board descriptions must configure SPI mode and chip-select polarity correctly; the comments note `SPI_CS_HIGH` is often required unless an inverter is present.

## Risks
The driver has no alarm, NVRAM, trickle charger, or oscillator-status support. Detection is heuristic because SPI has no device identity handshake. `spi_setup()` is not called to enforce mode in probe; it validates supplied settings and returns errors. Weekday and year assumptions are fixed to Linux `tm_wday + 1` and 2000-2099.

## Test/Build Signals
Build requires SPI and RTC support. Runtime tests should verify control-register detection, write-protect enablement, clock burst read/write round trips, correct SPI mode/CS polarity on target boards, and clean failure when SPI speed or phase is invalid.
