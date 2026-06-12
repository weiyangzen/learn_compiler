# Research: sources/linux/drivers/rtc/rtc-rv3028.c

## Purpose
This file implements an I2C RTC driver for the Micro Crystal RV3028. It supports timekeeping, alarms, timestamp/event reporting, offset calibration, backup-switch parameters, battery-backed RAM, EEPROM access, trickle charger configuration, and optional clock output.

## Important APIs and Data Structures
`struct rv3028_data` stores the regmap, RTC device, type, and optional `clk_hw`. `rv3028_rtc_ops` provides time, alarm, offset, ioctl, and RTC parameter callbacks. NVMEM callbacks expose RAM and EEPROM, `rv3028_attr_group` exposes timestamp sysfs attributes, and common-clock callbacks implement the optional `rv3028-clkout`.

## Control Flow
Probe initializes the I2C regmap, reads status, allocates the RTC device, optionally requests a threaded IRQ, configures alarm-day mode and timestamping, applies trickle charger settings, adds timestamp attributes, registers RTC ops, registers nvmem regions, and optionally registers a clock provider. Time read rejects power-on-reset status, then bulk-reads BCD time registers. Time set bulk-writes time and clears `PORF`. Alarm set rounds nonzero seconds to the next minute, disables alarm/update IRQs, clears flags, writes alarm registers, and reenables active RTC timers. EEPROM-backed configuration uses `EERD`, busy polling, and explicit EEPROM update commands.

## Dependencies
The file depends on I2C, regmap, RTC, interrupt handling, bitfield helpers, nvmem-through-RTC registration, device properties, sysfs attributes, and optionally the common clock framework.

## Integration Points
`module_i2c_driver(rv3028_driver)` registers the I2C driver with OF, ACPI, and I2C IDs. `rtc_add_group()` exposes timestamp attributes on the RTC device. `devm_rtc_nvmem_register()` provides `rv3028_nvram` and `rv3028_eeprom`. When common-clock support is built, `of_clk_add_provider()` exposes `clock-output-names` or `rv3028-clkout`.

## Risks
EEPROM update sequences are timing-sensitive and must restore `EERD` state on failures. Alarm precision is minute-based and seconds are rounded, so callers expecting second precision need RTC feature awareness. Timestamp sysfs paths depend on event flags and counts being coherent. Trickle and backup-switch settings are persistent EEPROM-backed state, so erroneous device properties can permanently alter hardware configuration.

## Test and Build Signals
Compile signals include successful builds with and without `CONFIG_COMMON_CLK`. Runtime validation should cover power-on-reset rejection, `set_time` clearing `PORF`, alarm IRQ delivery and flag clearing, timestamp sysfs reads/reset, nvmem RAM/EEPROM round trips, offset bounds, and clkout rate/enable behavior if built.
