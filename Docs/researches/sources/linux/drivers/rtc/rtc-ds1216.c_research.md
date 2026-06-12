# Research: sources/linux/drivers/rtc/rtc-ds1216.c

## Purpose
`rtc-ds1216.c` supports the Dallas DS1216 "SmartWatch" style RTC through a platform MMIO aperture. The device is accessed by writing a magic 64-bit pattern and then shifting time bits through the least significant data bit.

## Important APIs/Data Structures
`struct ds1216_regs` mirrors the eight clock bytes: hundredths/tenths, seconds, minutes, hours, weekday, day, month, and year. `struct ds1216_priv` stores the RTC device and mapped I/O address. Low-level routines `ds1216_read()`, `ds1216_write()`, and `ds1216_switch_ds_to_clock()` implement the serial bit protocol. `ds1216_rtc_ops` provides read/write time.

## Control Flow
Probe maps the platform resource, registers the RTC, and performs a dummy read to place the chip in a known state. Time reads switch to clock mode with the magic sequence, read 64 bits, decode BCD fields, handle 12-hour AM/PM mode, and map years below 70 to 2000-2069. Time writes first read existing registers to preserve hour mode and weekday bits, updates BCD time fields, clears fractional seconds, switches to clock mode again, and writes the full register image.

## Dependencies
The driver depends on platform MMIO mapping, RTC class registration, BCD helpers, and simple byte I/O accessors.

## Integration Points
It binds platform devices named `rtc-ds1216` and module alias `platform:rtc-ds1216`. Board code must provide the special memory window where reads/writes drive the DS1216 serial protocol.

## Risks
The protocol is timing/order sensitive; extra reads can alter internal state. `tm_mon` handling reads and writes the chip month value directly without subtracting or adding one consistently, so callers must validate behavior carefully. Weekday storage uses raw `tm_wday` while reads subtract one. There is no alarm, oscillator status, IRQ, or range metadata.

## Test/Build Signals
Build needs platform, MMIO, BCD, and RTC support. Runtime tests should verify known-state dummy read, read/write round trips, 12-hour and 24-hour modes if firmware can set them, year rollover around 1999/2000 assumptions, and no accidental protocol desynchronization.
