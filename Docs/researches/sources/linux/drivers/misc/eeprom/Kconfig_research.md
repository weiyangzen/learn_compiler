# Research: sources/linux/drivers/misc/eeprom/Kconfig

## Purpose
This Kconfig file defines the EEPROM support menu and the configuration symbols for multiple EEPROM/FRAM/SPD-related drivers under `drivers/misc/eeprom`.

## Important APIs/data structures
Important symbols in the listed file include `EEPROM_AT24`, `EEPROM_AT25`, `EEPROM_MAX6875`, `EEPROM_93CX6`, `EEPROM_93XX46`, `EEPROM_DIGSY_MTC_CFG`, `EEPROM_IDT_89HPESX`, `EEPROM_EE1004`, and `EEPROM_M24LR`. The listed work item directly includes code for AT24, AT25, DIGSY_MTC, EE1004, and 93CX6.

Several options select subsystems: AT24 selects NVMEM, NVMEM_SYSFS, REGMAP, and REGMAP_I2C; AT25 selects NVMEM, NVMEM_SYSFS, and SPI_MEM; EE1004 selects NVMEM and NVMEM_SYSFS.

## Control flow
Kconfig has no runtime flow. Its selection/dependency flow controls which driver objects are built and which helper subsystems are enabled. The menu help also documents operational constraints, such as SMBus limitations for AT24 and the need to select the 93XX46 driver for DigsyMTC board EEPROM access.

## Dependencies
Dependencies include I2C, SPI, SYSFS, GPIO_MPC5200, SPI_GPIO, and selected NVMEM/REGMAP/SPI_MEM helpers depending on the option. `EEPROM_DIGSY_MTC_CFG` depends on GPIO and SPI GPIO support because it statically registers a bit-banged SPI EEPROM.

## Integration points
The symbols feed `sources/linux/drivers/misc/eeprom/Makefile`, which maps each enabled option to its object file. The resulting drivers integrate with I2C, SPI, nvmem, sysfs, and platform/board setup depending on the selected symbol.

## Risks
Misconfigured EEPROM size/address-width/page-size options can cause data loss, which the AT24 help explicitly warns about. Enabling board-specific DigsyMTC support on inappropriate hardware would register fixed GPIO/SPI resources that do not match the platform.

## Test/build signals
Build signals are Kconfig selections producing the expected modules: `at24`, `at25`, `eeprom_93cx6`, `eeprom_93xx46`, `digsy_mtc_eeprom`, `ee1004`, and others as configured. Dependency resolution should ensure required bus and nvmem/regmap helpers are present.
