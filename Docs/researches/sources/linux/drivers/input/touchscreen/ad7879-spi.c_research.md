# Research: sources/linux/drivers/input/touchscreen/ad7879-spi.c

## Purpose
`ad7879-spi.c` is the SPI bus glue for AD7879/AD7889 touchscreen controllers. It configures SPI regmap command formatting and delegates touchscreen, GPIO, sysfs, and PM behavior to the common AD7879 core in `ad7879.c`.

## Important APIs/Data Structures
The file defines SPI-specific command masks: `AD7879_CMD_MAGIC`, `AD7879_CMD_READ`, and a maximum SPI clock of 5 MHz. `ad7879_spi_regmap_config` uses 16-bit register framing, 16-bit values, register range 0..15, and regmap read/write flag masks matching the chip command encoding. `ad7879_spi_probe()` validates clock speed, creates a SPI regmap, and calls `ad7879_probe()` with `BUS_SPI` and expected device ID `0x7A`.

## Control Flow
SPI probe rejects overly fast SPI devices, initializes `devm_regmap_init_spi()`, and hands the resulting regmap to the core. The `spi_driver` publishes `ad7879_groups` and `ad7879_pm_ops` from the shared core and registers with `module_spi_driver()`.

## Dependencies
This wrapper depends on SPI core, regmap SPI support, OF matching when enabled, and the exported symbols from `ad7879.c`. The common core assumes a valid IRQ and firmware properties for pressure and plate resistance.

## Integration Points
The compatible string is `"adi,ad7879"` and the module alias is `spi:ad7879`. The wrapper's main integration point is the shared `ad7879_probe()` interface, allowing the same input and GPIO logic to support both SPI and I2C transports.

## Risks
The strict 5 MHz clock check can reject boards with incorrectly specified `spi-max-frequency`. Incorrect SPI command masks or register width settings would corrupt all core register accesses. Because the common core checks the revision/product ID, using this wrapper for the I2C-suffixed device variant would fail the expected ID check.

## Test/Build Signals
Build should include the shared AD7879 core and SPI wrapper. Runtime probe should avoid `"SPI CLK ... Hz?"`, pass core revision validation against `0x7A`, register the input device, and expose the shared `disable` sysfs attribute. Touch IRQs and PM should behave identically to the I2C variant once regmap reads and writes work.
