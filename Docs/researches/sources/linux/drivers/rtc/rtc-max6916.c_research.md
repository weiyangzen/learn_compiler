# Research: sources/linux/drivers/rtc/rtc-max6916.c

## Purpose
This file implements a SPI RTC driver for the Maxim MAX6916 low-current RTC. It provides basic RTC time read/write and initializes control/status bits during probe.

## Important APIs and Data Structures
`max6916_read_reg()` and `max6916_write_reg()` implement SPI register access. `max6916_read_time()` uses clock-burst read, while `max6916_set_time()` uses clock-burst write. `max6916_rtc_ops` exposes read and set time.

## Control Flow
Probe configures SPI mode 3 and 8-bit words, reads the seconds register, clears control-register write protect, updates the status register to enable oscillator/clear stop state/configure filtering, logs control/status registers, and registers the RTC. Reads decode burst BCD fields and assume years 2000-2099. Writes reject years outside 2000-2099, build a burst buffer, and send it over SPI.

## Dependencies
The driver depends on SPI, RTC core, BCD helpers, and module SPI registration. It does not use OF or ACPI match tables in this file.

## Integration Points
The SPI driver name is `max6916`; users must instantiate that SPI device name. The driver has no alarm, IRQ, wakeup, NVMEM, or clock integration.

## Risks
Probe modifies write-protect and status bits unconditionally after minimal detection. The status mask `data & 0x1B` is hardware-specific and should be checked when porting to variants. Years outside 2000-2099 are rejected. There is no explicit RTC range assigned to the RTC device.

## Test and Build Signals
Build requires SPI and RTC support. Runtime signals include successful SPI setup, probe register logs, correct BCD burst read/write, year-range rejection, and oscillator status behavior after probe.
