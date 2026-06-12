# Research: sources/linux/drivers/rtc/rtc-rx4581.c

## Purpose
This file implements a simple SPI RTC driver for the Epson RX4581. It supports RTC time read and set operations through direct SPI register transactions.

## Important APIs and Data Structures
The driver uses no private state beyond the registered `rtc_device`. `rx4581_rtc_ops` provides `read_time` and `set_time`. Register access is implemented by `rx4581_get_reg()` and `rx4581_set_reg()`, with read commands using bit 7 and write commands using the low register nibble.

## Control Flow
Probe verifies basic register access by reading the seconds register, registers the RTC device, and stores it as SPI driver data. Time read clears and rechecks the update flag around a bulk seven-byte read to avoid inconsistent snapshots, warns on voltage-low, and converts BCD fields into `rtc_time`. Time set builds an eight-byte write buffer, sets the STOP bit, writes time registers, clears the voltage-low flag, and clears STOP to restart the clock.

## Dependencies
The file depends on the SPI core, RTC class APIs, BCD conversion, and `ilog2()` for weekday bit decoding. It has no OF or ACPI match table in this source.

## Integration Points
`module_spi_driver(rx4581_driver)` registers the SPI driver and `MODULE_DEVICE_TABLE(spi, rx4581_id)` provides module aliasing. The RTC integration is limited to time read/set; no alarm, ioctl, nvmem, or IRQ callbacks are registered.

## Risks
Voltage-low is logged but does not make `read_time` fail, so consumers may accept unreliable time. Year conversion assumes 1970-2069 by adding 100 only for years below 70. The read loop depends on update-flag clearing and could spin until hardware stops setting UF. SPI mode constraints are not validated in this driver.

## Test and Build Signals
Build should validate SPI driver registration and the RTC class callback signatures. Runtime tests should include probe register access, repeated reads across update boundaries, `hwclock --systohc` style set/read cycles, VLF behavior, and year mapping around 2069/2070 expectations.
