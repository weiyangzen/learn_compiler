# Research: sources/linux/sound/soc/codecs/tlv320aic32x4-spi.c

## Purpose
`tlv320aic32x4-spi.c` is the SPI transport wrapper for the shared TLV320AIC32x4/TLV320AIC32x6 codec driver. It adapts the shared regmap configuration to the codec's SPI address framing and then calls the common codec probe.

## Important APIs/Data Structures
- `aic32x4_spi_probe()` configures a 7-bit register address, 1 pad bit, 8-bit value, and read flag mask `0x01`.
- `aic32x4_spi_remove()` calls the shared remove helper.
- `aic32x4_spi_id[]` maps SPI IDs to `AIC32X4_TYPE_AIC32X4` or `AIC32X4_TYPE_AIC32X6`.
- `aic32x4_of_id[]` provides OF compatible matches for the SPI variants.
- `aic32x4_spi_driver` is registered through `module_spi_driver()`.

## Control Flow
On SPI probe, the wrapper copies `aic32x4_regmap_config`, applies SPI-specific register framing fields, initializes a devm SPI regmap, reads the model type from device match data, and delegates to `aic32x4_probe()`. Remove delegates to `aic32x4_remove()`.

## Dependencies
- SPI driver core and SPI regmap backend.
- Shared AIC32x4 register definitions and exported probe/remove helpers.
- OF matching for `ti,tlv320aic32x4` and `ti,tlv320aic32x6`.

## Integration Points
- Uses the same component driver, DAI ops, clock tree, regulator setup, and GPIO reset handling as the I2C wrapper.
- Exposes module aliases for SPI modalias autoloading.
- The bus wrapper leaves TAS2505 support to I2C only in this file.

## Risks
- The SPI wrapper assumes the codec uses the configured 7-bit register plus pad/read-flag protocol; any board wiring or device variant mismatch breaks all register traffic.
- Match data must be present for a meaningful `enum aic32x4_type`.
- There is no local validation that a returned regmap is usable before entering the shared probe.

## Test/Build Signals
- Build requires SPI and regmap SPI support plus the shared AIC32x4 driver.
- Binding should create a `tlv320aic32x4` SPI driver instance and register the codec DAI.
- Runtime validation is successful playback/capture with SPI register writes visible on the bus or through regmap debug.
