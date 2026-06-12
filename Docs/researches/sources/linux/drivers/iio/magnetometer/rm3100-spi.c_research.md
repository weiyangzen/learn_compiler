# Research: sources/linux/drivers/iio/magnetometer/rm3100-spi.c

## Purpose
This file is the SPI transport wrapper for the PNI RM3100 magnetometer core. It configures SPI bus parameters, creates an SPI regmap, and delegates sensor behavior to `rm3100-core.c`.

## Important APIs/Data Structures
`rm3100_regmap_config` uses 8-bit registers/values, core-exported access tables, SPI `read_flag_mask = 0x80`, and RBTREE cache. `rm3100_probe()` sets SPI mode 0 and a 1 MHz maximum speed, calls `spi_setup()`, initializes regmap, and calls `rm3100_common_probe()` with the SPI IRQ. The OF table matches `pni,rm3100`.

## Control Flow
Probe first applies SPI settings, then initializes regmap. If both succeed, common probe handles IIO device setup, optional IRQ trigger, buffer setup, and registration.

## Dependencies
It depends on SPI, regmap-SPI, the RM3100 shared header/core, OF matching, and namespace `IIO_RM3100`.

## Integration Points
It registers an SPI driver named `rm3100-spi` and is built by `CONFIG_SENSORS_RM3100_SPI`, which selects the shared core and `REGMAP_SPI`.

## Risks
There is no SPI ID table, so this wrapper expects OF-style enumeration. Forcing SPI mode and speed is required by the driver but should be checked against board/controller constraints. A wrong read flag mask would break all bulk data reads.

## Test/Build Signals
Build with `SENSORS_RM3100_SPI=m` and ensure the core namespace imports resolve. Runtime tests should confirm OF probe, SPI setup, regmap reads/writes, IRQ forwarding, direct magnetic reads, sample-frequency writes, and buffered operation.
