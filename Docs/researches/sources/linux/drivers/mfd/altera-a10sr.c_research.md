# Research: sources/linux/drivers/mfd/altera-a10sr.c

## Purpose
Provides the SPI MFD parent for the Altera Arria 10 System Resource MAX5 chip. It exposes a constrained 8-bit regmap and registers GPIO and reset child devices.

## Important APIs/Data Structures
- `altr_a10sr_subdev_info[]` registers `altr_a10sr_gpio` and `altr_a10sr_reset` with OF compatibles.
- `altr_a10sr_reg_readable()`, `altr_a10sr_reg_writeable()`, and `altr_a10sr_reg_volatile()` define the register access policy.
- `altr_a10sr_regmap_config` uses no cache, single-byte SPI transfers, and separate read/write flag masks.
- `altr_a10sr_spi_probe()` configures SPI mode 3, 8 bits per word, initializes regmap, and adds children.

## Control Flow
Probe allocates parent state, sets SPI transfer parameters, initializes `devm_regmap_init_spi()`, and then registers the subdevices through `devm_mfd_add_devices()`. The driver is registered as a built-in SPI driver and matches `altr,a10sr` or `a10sr`.

## Dependencies
Depends on SPI core, regmap SPI, MFD core, and register definitions from `linux/mfd/altera-a10sr.h`.

## Integration Points
The GPIO and reset children use the parent regmap and OF-compatible names to bind under the same SPI device. Regmap access tables protect the firmware-backed register space from unsupported child accesses.

## Risks
SPI mode and command flag masks are part of the device protocol; changing them can make all child functions unreadable. The register access callbacks must remain synchronized with header register definitions and child driver expectations.

## Test/Build Signals
Build with Arria 10 System Resource support and SPI/regmap. Runtime signals include successful SPI setup, child device probing, valid register reads for version/power-good fields, and writable LED/reset paths.
