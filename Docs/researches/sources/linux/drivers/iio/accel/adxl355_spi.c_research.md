# Research: sources/linux/drivers/iio/accel/adxl355_spi.c

## Purpose
`adxl355_spi.c` is the SPI transport frontend for the shared ADXL355/ADXL359 IIO core. It defines the SPI register protocol for regmap, match tables, and a probe function that delegates sensor behavior to `adxl355_core_probe()`.

## Important APIs/Data Structures
- `adxl355_spi_regmap_config` uses 7 register bits, 1 pad bit, 8 value bits, `read_flag_mask = BIT(0)`, `max_register = 0x2F`, and core-exported access tables.
- `adxl355_spi_id[]` maps `adxl355` and `adxl359` SPI IDs to `adxl35x_chip_info[]`.
- `adxl355_of_match[]` maps `adi,adxl355` and `adi,adxl359` compatibles.
- `adxl355_spi_probe()` obtains SPI match data, initializes managed SPI regmap, and calls the shared core probe.
- `module_spi_driver()` registers the SPI driver.

## Control Flow
When an SPI device binds, probe retrieves chip metadata using `spi_get_device_match_data()` and fails if no metadata is present. It initializes a SPI regmap using the ADXL355 protocol shape and access tables, logs and returns initialization errors, then calls `adxl355_core_probe()` for hardware reset/validation, IIO setup, triggered-buffer support, optional DRDY trigger setup, and device registration.

## Dependencies
- SPI device model and SPI/OF match tables.
- Regmap SPI support.
- Shared ADXL355 core exports under namespace `IIO_ADXL355`.
- Correct SPI wiring consistent with the 7-bit-address plus pad-bit protocol.

## Integration Points
- Built as `adxl355_spi.o` when `CONFIG_ADXL355_SPI` is enabled.
- Imports `IIO_ADXL355`.
- Supplies SPI transport access while leaving channel, filter, calibration, trigger, and buffer behavior in the core.

## Risks
- The SPI regmap format is device-protocol-specific; wrong `reg_bits`, `pad_bits`, or read flag would shift all transactions.
- Missing match data returns `-EINVAL`, so all supported modaliases/compatibles must include `.driver_data`/`.data`.
- Transport frontend does not enforce a max SPI frequency in this file; timing constraints must be handled elsewhere if needed.

## Test/Build Signals
- Requires `CONFIG_SPI`, `CONFIG_REGMAP_SPI`, and `CONFIG_ADXL355_SPI`.
- Build should produce `adxl355_spi` and `adxl355_core`.
- Probe tests should cover ADXL355/ADXL359 SPI IDs and OF compatibles, regmap transaction formatting, and DRDY-triggered buffered operation through the core.
