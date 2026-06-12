# Research: sources/linux/drivers/mfd/da9052-spi.c

## Purpose
This file is the SPI transport driver for DA9052 and DA9053 PMIC variants. It configures the SPI controller, adapts the shared DA9052 regmap configuration to the PMIC SPI wire format, and delegates device setup and teardown to the DA9052 MFD core.

## Important APIs/Data Structures
- `da9052_spi_probe()` allocates `struct da9052`, configures SPI mode and word size, creates a SPI regmap, and calls `da9052_device_init()`.
- The local `struct regmap_config config` starts from `da9052_regmap_config` and overrides read flag, register bits, pad bits, value bits, and single read/write behavior.
- `da9052_spi_id` maps SPI modalias names to DA9052/DA9053 chip IDs.
- `da9052_spi_driver` is registered through `subsys_initcall()`.

## Control Flow
At subsystem init, the SPI driver is registered. Probe sets `SPI_MODE_0` and 8-bit words, initializes the regmap with a 7-bit register plus pad/read flag layout, then invokes the common DA9052 initialization path. Remove retrieves driver data and calls `da9052_device_exit()`.

## Dependencies
- SPI core and regmap SPI support.
- DA9052 core symbols and shared register map policy.
- Chip variant constants from DA9052 headers.

## Integration Points
- Provides the SPI-backed register transport used by all DA9052 child drivers.
- Shares the same MFD children and IRQ setup as the I2C transport through `da9052_device_init()`.
- Uses modalias IDs rather than OF matching in this file.

## Risks
- The SPI regmap bit layout is transport-specific; changing `read_flag_mask`, `reg_bits`, or `pad_bits` can corrupt all register access.
- `spi_setup()` return value is not checked, so later regmap failures may be the first visible signal of bad bus configuration.
- Unlike the I2C path, this file does not install the I2C errata `fix_io` hook.

## Test/Build Signals
- Build should register a SPI driver named `da9052`.
- Runtime validation is successful regmap creation and DA9052 MFD child registration over SPI.
- SPI bus tracing or register read/write smoke tests can confirm the command format.
