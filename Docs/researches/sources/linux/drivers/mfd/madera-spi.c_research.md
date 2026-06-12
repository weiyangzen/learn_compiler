# Research: sources/linux/drivers/mfd/madera-spi.c

## Purpose
`madera-spi.c` is the SPI transport frontend for Cirrus Logic Madera codecs. It mirrors the I2C frontend but initializes SPI regmaps before handing the device to the shared Madera core.

## Important APIs/Data Structures
The probe selects codec-specific 16-bit and 32-bit SPI `struct regmap_config` objects. `madera_spi_ids` maps SPI device IDs to Madera types. The driver uses shared `madera_pm_ops`, `madera_of_match`, `madera_name_from_type()`, `madera_dev_init()`, and `madera_dev_exit()`.

## Control Flow
`madera_spi_probe()` obtains match data, checks that the matching codec family is built in, allocates state, creates two SPI regmaps, stores type/name/device/IRQ, and calls `madera_dev_init()`. Remove obtains state via `spi_get_drvdata()` and calls `madera_dev_exit()`.

## Dependencies
The file depends on SPI, regmap, OF matching, Madera core headers, and internal regmap declarations in `madera.h`.

## Integration Points
It is the bus binding layer for SPI-connected codecs; all codec-specific power, reset, patch, PM, and child-device behavior is in `madera-core.c`.

## Risks
The driver relies on valid match data from either SPI IDs or OF matching. If a family Kconfig option is absent, probe fails before allocating state.

## Test/Build Signals
Build signals are successful linkage to the selected SPI regmap config symbols. Runtime signals are two regmaps created, `madera_dev_init()` success, and remove invoking the shared exit path.
