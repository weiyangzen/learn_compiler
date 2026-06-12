# Research: sources/linux/sound/soc/codecs/tlv320aic3x-spi.c

## Purpose
`tlv320aic3x-spi.c` is the SPI bus wrapper for the TLV320AIC3x codec family. It adapts the common regmap definition for SPI framing and delegates component registration to `aic3x_probe()`.

## Important APIs/Data Structures
- `aic3x_spi_probe()` creates a SPI regmap with 7 register bits, 1 pad bit, 8 value bits, and read flag `0x01`.
- `aic3x_spi_remove()` calls `aic3x_remove()`.
- `aic3x_spi_id[]` maps SPI modaliases to AIC3x model constants.
- `aic3x_of_id[]` lists OF compatibles.
- `aic3x_spi_driver` is registered with `module_spi_driver()`.

## Control Flow
On probe, the wrapper logs a debug message, copies `aic3x_regmap`, applies SPI-specific framing, creates the regmap, reads the SPI ID's driver data, and calls the common probe. Remove delegates to the common remove path.

## Dependencies
- SPI core and regmap SPI backend.
- OF matching support.
- `tlv320aic3x.h` for model IDs and shared function declarations.

## Integration Points
- Shares the common ASoC component, DAI ops, controls, DAPM graph, regulators, and reset handling from `tlv320aic3x.c`.
- Supports the same model aliases as the I2C wrapper.
- Provides SPI modalias table entries for module autoloading.

## Risks
- `spi_get_device_id()` is used directly, so a pure OF match without a corresponding SPI ID path could fail if no ID is available.
- OF match entries do not include model `.data`; model selection depends on SPI ID driver data.
- All register access depends on the exact SPI read flag and padding format.

## Test/Build Signals
- Build requires SPI and the shared AIC3x codec object.
- Probe should emit the debug message when dynamic debug is enabled and register `tlv320aic3x-hifi`.
- Functional validation is successful SPI register writes during power-up, DAI format setup, and PCM streaming.
