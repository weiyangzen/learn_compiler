# Research: sources/linux/drivers/mfd/tps65912-spi.c

## Purpose
This is the SPI transport frontend for TPS65912 PMICs. It initializes SPI regmap access and delegates all shared MFD setup to the TPS65912 core.

## Important APIs/Data Structures
The OF match table recognizes `ti,tps65912`, and the SPI ID table contains `tps65912`. `tps65912_spi_probe()` allocates `struct tps65912`, stores it with `spi_set_drvdata()`, sets `dev` and `irq`, and creates a regmap with `devm_regmap_init_spi()` and `tps65912_regmap_config`.

## Control Flow
Probe allocates state, initializes the SPI regmap, returns an error if regmap setup fails, and then calls `tps65912_device_init()` to add IRQ and child devices. Registration uses `module_spi_driver()`.

## Dependencies
The file depends on SPI, regmap, module support, and shared TPS65912 declarations/exports from `linux/mfd/tps65912.h`.

## Integration Points
This frontend lets the same `tps65912-core.c` serve SPI-attached PMICs. Regulator and GPIO children are created by the core and use the parent SPI-backed regmap.

## Risks
The frontend does not configure SPI mode, speed, or special protocol behavior; it relies on default regmap SPI handling and board/device description. Missing or invalid `spi->irq` is handled only indirectly by the core. No explicit remove hook exists because devm handles frontend resources.

## Test/Build Signals
Runtime signals include SPI device match, regmap initialization success, common core initialization success, and working child register/IRQ access through the SPI-backed regmap.
