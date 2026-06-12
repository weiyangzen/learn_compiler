# Research: sources/linux/drivers/rtc/rtc-em3027.c

## Purpose
This file implements a simple I2C RTC driver for the EM Microelectronic EM3027. It supports reading and setting calendar time using BCD watch registers.

## Important APIs and Data Structures
- `em3027_get_time()` reads seven watch registers starting at `EM3027_REG_WATCH_SEC`.
- `em3027_set_time()` writes the same seven time fields.
- `em3027_rtc_ops` exposes `.read_time` and `.set_time`.
- I2C/OF match tables identify `"em3027"` and `"emmicro,em3027"`.

## Control Flow
Probe checks `I2C_FUNC_I2C`, registers an RTC device with `devm_rtc_device_register()`, and stores the RTC as client data. Time read performs a two-message transfer with a one-byte register pointer followed by a seven-byte read, then converts BCD fields and assumes years are 2000-2099. Time set builds one eight-byte I2C write containing the register pointer plus BCD time fields.

## Dependencies
The driver depends on I2C, RTC core, BCD helpers, OF matching, and module infrastructure. It does not implement alarms, IRQs, nvmem, sysfs, or voltage status.

## Integration Points
The I2C driver name is `rtc-em3027`; device tree can use `emmicro,em3027`. User space receives a basic RTC with the default RTC core feature set minus unsupported operations.

## Risks
The driver ignores alarm and status registers defined at the top of the file. It assumes a 2000-based century without range checks. It does not inspect oscillator, reset, IRQ, or status flags, so invalid hardware time may be surfaced as valid. Partial I2C transfers return `-EIO`.

## Test/Build Signals
Build with EM3027 RTC support and an I2C adapter supporting plain I2C transfers. Runtime signals are successful registration, correct BCD read/write behavior, and expected failure on forced short I2C transfers.
