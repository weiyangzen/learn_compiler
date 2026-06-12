# Research: sources/linux/drivers/rtc/rtc-max6900.c

## Purpose
This file implements an I2C RTC class driver for the Maxim MAX6900. It supports reading and setting BCD calendar time, including the separate century register and write-protect handling.

## Important APIs and Data Structures
The driver has no private state beyond the I2C client and RTC device. `max6900_i2c_read_regs()` performs a burst read of the first eight registers plus a separate century read. `max6900_i2c_write_regs()` writes century first, delays, writes the burst block, delays, and sets write protect through the control byte. `max6900_rtc_ops` exposes read and set time.

## Control Flow
Probe verifies plain I2C transfer support and registers the RTC device. Time reads fetch the burst and century registers through multi-message `i2c_transfer()` and decode BCD fields. Time writes clear write protection, populate a register buffer with BCD fields and BCD century, set the write-protect bit in the control byte, and write the century and burst blocks with the required post-write delay.

## Dependencies
The driver depends on I2C transfer support, RTC core, BCD helpers, and `msleep()` for the chip's write idle time.

## Integration Points
It binds to I2C ID `max6900` as driver `rtc-max6900`. There is no OF table, alarm support, IRQ handling, NVMEM, or range declaration in this file.

## Risks
All register reads require exactly four I2C messages to complete; partial completion is treated as `-EIO`. The driver assumes 24-hour BCD mode by masking the hour with `0x3f`. There is no explicit date range validation beyond RTC core behavior and the chip's BCD century representation.

## Test and Build Signals
Build requires I2C and RTC support. Runtime validation should include I2C functionality detection, write-protect clearing and restoring, required write delays, century register round-trips, and time read/write in 20xx and other centuries supported by the chip.
