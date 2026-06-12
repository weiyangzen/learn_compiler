# Research: sources/linux/drivers/rtc/rtc-rv3032.c

## Purpose
This file implements the I2C RTC driver for the Micro Crystal RV3032. It supports RTC time, minute-resolution alarms, offset calibration, backup-switch mode, EEPROM/RAM nvmem, trickle charger setup, optional clock output, and optional hwmon temperature reporting.

## Important APIs and Data Structures
`struct rv3032_data` stores the regmap, RTC device, trickle charger state, and optional clock hardware. `rv3032_rtc_ops` provides RTC operations for time, offset, ioctl, alarm, and parameter get/set. EEPROM helpers use `rv3032_enter_eerd()`, `rv3032_update_cfg()`, and direct EEPROM command registers. Clock output and hwmon are implemented through `clk_ops` and `hwmon_chip_info` structures.

## Control Flow
Probe initializes an I2C regmap, reads status, allocates the RTC, optionally requests a threaded IRQ, applies trickle charger setup, marks supported features, registers the RTC, registers RAM and EEPROM nvmem regions, optionally registers clkout, and registers hwmon. Time reads reject `PORF` or `VLF` and convert a seven-byte BCD time block. Alarm set clears AF, writes minute/hour/day alarm registers, and reenables `AIE`/`UIE` based on active RTC timers. Offset and backup-switch writes go through EEPROM-backed update sequences.

## Dependencies
Dependencies include I2C, regmap, bitfield helpers, RTC, IRQs, nvmem through the RTC core, common-clock APIs when enabled, and hwmon APIs when reachable.

## Integration Points
`module_i2c_driver(rv3032_driver)` registers the OF/ACPI-matched I2C driver. The RTC nvmem providers expose `rv3032_nvram` and `rv3032_eeprom`. Optional clock output is registered as `rv3032-clkout` or the DT-provided `clock-output-names`. Optional hwmon registers a temperature input device named `rv3032`.

## Risks
Persistent configuration writes use EEPROM update commands and busy polling, so incomplete error handling could leave `EERD` enabled. Backup-switch parameter setting is rejected after trickle charger setup, coupling two configuration interfaces. Alarm resolution is marked as minute-only. Temperature reads loop until two consecutive samples match because temperature registers are not shadowed.

## Test and Build Signals
Build checks should include configurations with and without common-clock and hwmon support. Runtime signals include power/voltage flag rejection, successful `set_time` clearing flags, alarm IRQ and flag clearing, offset clamp behavior, nvmem RAM/EEPROM reads and writes, backup-switch parameter handling, clkout rates, and stable hwmon temperature reads.
