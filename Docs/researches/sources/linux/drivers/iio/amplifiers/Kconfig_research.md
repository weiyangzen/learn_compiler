# Research: sources/linux/drivers/iio/amplifiers/Kconfig

## Purpose

This Kconfig file defines the IIO Amplifiers menu and configuration symbols for gain amplifier and attenuator drivers.

## Important APIs/Data Structures

- `config AD8366` enables AD8366 and related SPI gain amplifier/attenuator support.
- `config ADA4250` enables the ADI ADA4250 SPI instrumentation amplifier driver.
- `config ADL8113` enables the ADI ADL8113 GPIO-controlled low-noise amplifier driver.
- `config HMC425` enables HMC425A-style GPIO gain amplifier/attenuator support.

## Control Flow

Kconfig exposes each tristate option under the `Amplifiers` menu. Selected symbols drive object inclusion in the local Makefile. Dependency clauses ensure required buses or GPIO support exist before users can enable each driver.

## Dependencies

AD8366 depends on SPI and GPIOLIB and selects BITREVERSE. ADA4250 depends on SPI and selects REGMAP_SPI. ADL8113 and HMC425 depend on GPIOLIB. The help text documents module names and supported device families.

## Integration Points

The symbols map to `ad8366.o`, `ada4250.o`, `adl8113.o`, and `hmc425a.o` in `drivers/iio/amplifiers/Makefile`. For AD8366, this Kconfig entry is the build gate for many compatible chip IDs handled in one driver.

## Risks

Incorrect dependencies cause configuration combinations that fail to build or hide valid drivers. The AD8366 help list must stay synchronized with the C driver's ID tables. The file requests alphabetical order for future additions.

## Test/Build Signals

Build signals are module or built-in objects generated for each enabled symbol, with dependency resolution during kernel configuration and no unresolved references during compilation.
