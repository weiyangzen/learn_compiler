# Research: sources/linux/drivers/rtc/rtc-ds1347.c

## Purpose
`rtc-ds1347.c` implements basic SPI RTC support for the Dallas DS1347. It focuses on time read/write using clock-burst transfers and century register handling.

## Important APIs/Data Structures
The driver uses a regmap with 8-bit registers/values, read flag `0x80`, maximum register `0x3f`, and a write access table covering time/status registers. `ds1347_rtc_ops` provides only `read_time` and `set_time`.

## Control Flow
Probe configures SPI mode 3 and 8-bit words, initializes regmap, clears write protect in the control register, allocates an RTC with year range 0000-9999, and registers it. Time reads first check `DS1347_STATUS_REG` for oscillator stop, then repeatedly read the clock burst, century register, and seconds register until burst seconds match the standalone seconds read. Time writes set the oscillator-disable bit while programming, write the clock burst, write the BCD century value, and finally clear oscillator-disable and oscillator-stop flags.

## Dependencies
The file depends on SPI, regmap, RTC core, BCD helpers, and platform device headers inherited from older style includes.

## Integration Points
It registers SPI driver `ds1347`. Userspace sees standard RTC time operations; there is no alarm, IRQ, NVRAM, or sysfs support.

## Risks
`spi_setup()` return value is ignored in probe, so failed SPI reconfiguration may only surface as regmap errors. The read loop has no explicit retry bound if seconds never stabilize. The century calculation assumes Linux `tm_year` offset from 1900 and writes `tm_year / 100 + 19`. Oscillator-stop status makes reads invalid until time is set.

## Test/Build Signals
Build requires SPI, regmap, BCD, and RTC support. Runtime validation should cover SPI mode setup, clearing write protect, set/read round trips across century boundaries, oscillator-stop rejection, and read-loop stability around second rollover.
