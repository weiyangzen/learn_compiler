# Research: sources/linux/drivers/misc/eeprom/digsy_mtc_eeprom.c

## Purpose
This board-specific file statically registers display-configuration EEPROM access for the DigsyMTC board by creating a bit-banged `spi_gpio` platform device and a 93xx46 EEPROM SPI board entry.

## Important APIs/data structures
Important static data includes fixed GPIO numbers for clock, chip select, data in/out, and output-enable; `digsy_mtc_spi_properties` with `"data-size" = 8`; `digsy_mtc_spi_node`; `eeprom_spi_gpio_data`; `digsy_mtc_eeprom` platform device; `eeprom_spi_gpiod_table`; and `digsy_mtc_eeprom_info` describing an `"eeprom-93xx46"` SPI device.

## Control flow
At `device_initcall` time, `digsy_mtc_eeprom_devices_init()` adds the GPIO lookup table, registers the SPI board info, attaches the software node to the `spi_gpio` platform device, and registers the platform device. On platform-device registration failure it removes the software node.

## Dependencies
The file depends on GPIO machine lookup APIs, platform-device registration, software node/device property APIs, SPI core, and `spi_gpio`. Kconfig restricts it to `GPIO_MPC5200 && SPI_GPIO`.

## Integration points
It integrates a board-specific GPIO wiring description with the generic `spi_gpio` controller and the `eeprom-93xx46` SPI EEPROM driver. It relies on the SPI bus number `1` and fixed controller label `"gpio@b00"`.

## Risks
The file itself contains a FIXME stating this should be represented in device tree rather than static GPIO grabbing. Fixed GPIO numbers and bus IDs are fragile outside the intended board. There is no unregister path because it is initcall-style board setup.

## Test/build signals
Build signal is inclusion when `CONFIG_EEPROM_DIGSY_MTC_CFG` is enabled. Runtime signals include registration of platform device `spi_gpio.1`, creation of an SPI device with modalias `eeprom-93xx46`, and working sysfs/nvmem behavior from the downstream 93xx46 driver.
