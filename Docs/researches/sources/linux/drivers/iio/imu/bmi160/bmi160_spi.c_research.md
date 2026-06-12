# Research: sources/linux/drivers/iio/imu/bmi160/bmi160_spi.c

## Purpose

This file is the SPI transport wrapper for the Bosch BMI160/BMI120 IIO driver. It creates the SPI regmap, selects a device name, and delegates chip initialization and IIO behavior to the shared BMI160 core.

## Important APIs/Data Structures

- `bmi160_spi_probe()` initializes `devm_regmap_init_spi()` with `bmi160_regmap_config` and calls `bmi160_core_probe()`.
- `bmi160_spi_id[]` lists `"bmi120"` and `"bmi160"` SPI IDs.
- `bmi160_acpi_match[]` and `bmi160_of_match[]` provide firmware matches.
- `bmi160_spi_driver` installs probe, ID table, firmware match tables, and shared PM ops.

## Control Flow

- On SPI probe, the wrapper creates a regmap over the SPI device, chooses the SPI ID name or device name, and calls `bmi160_core_probe(dev, regmap, name, true)`.
- The true `use_spi` flag tells the core to perform the BMI160 dummy read after soft reset before normal SPI register access.
- Module registration is provided by `module_spi_driver()`.

## Dependencies

- Depends on SPI, regmap-SPI, module/device table support, PM helpers, and the shared declarations in `bmi160.h`.
- Imports namespace `IIO_BMI160` to consume core exports.

## Integration Points

- Binds via SPI IDs, ACPI IDs, or OF compatibles for `"bosch,bmi120"` and `"bosch,bmi160"`.
- Installs `bmi160_core_pm_ops` so power management behavior remains shared with I2C.
- Delegates all IIO channels, triggers, regulators, and buffer behavior to `bmi160_core.c`.

## Risks

- The core depends on `use_spi=true` for the post-reset dummy read; passing the wrong value would break SPI communication on devices requiring the CS rising-edge sequence.
- The module author string is missing a closing `>` in source text; it is cosmetic but visible in module metadata.
- Namespace import must remain aligned with core exports.

## Test/Build Signals

- Build signal: `CONFIG_BMI160_SPI` should compile and link the SPI wrapper with `bmi160_core.o`.
- Probe signal: supported SPI/ACPI/OF devices should create a regmap and register an IIO device through the core.
- Runtime signal: failed dummy-read or regmap access after reset indicates SPI transport or chip-select sequencing problems.
