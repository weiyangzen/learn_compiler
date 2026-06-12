# Research: sources/linux/drivers/misc/eeprom/Makefile

## Purpose
This Makefile maps EEPROM Kconfig symbols to the driver object files built under `drivers/misc/eeprom`.

## Important APIs/data structures
Important Kbuild mappings include `CONFIG_EEPROM_AT24` to `at24.o`, `CONFIG_EEPROM_AT25` to `at25.o`, `CONFIG_EEPROM_93CX6` to `eeprom_93cx6.o`, `CONFIG_EEPROM_DIGSY_MTC_CFG` to `digsy_mtc_eeprom.o`, and `CONFIG_EEPROM_EE1004` to `ee1004.o`.

## Control flow
There is no runtime flow. Kbuild evaluates each `obj-$(CONFIG_...)` assignment and compiles the selected object files into built-in code or loadable modules according to the tristate/bool configuration.

## Dependencies
The Makefile depends on symbols defined in `eeprom/Kconfig`. Individual object dependencies are handled by source includes and Kconfig subsystem selections such as I2C, SPI, NVMEM, REGMAP, and SPI_MEM.

## Integration points
This file is the build integration point for the EEPROM drivers in the listed work item. It ensures the selected bus drivers and helper library driver are visible to the larger kernel build.

## Risks
The Makefile is direct, so risk is mainly a mismatch between Kconfig symbols and object names. Board-specific bool objects such as `digsy_mtc_eeprom.o` are built in when selected rather than loaded as ordinary discoverable bus drivers.

## Test/build signals
Build signals are the presence of the expected `.o` files in kernel build output when the corresponding `CONFIG_EEPROM_*` symbols are enabled.
