# Research: sources/linux/sound/soc/codecs/adau1977-i2c.c

## Purpose
Provides the I2C transport driver for ADAU1977/ADAU1978/ADAU1979 ADC devices and binds I2C discovery to the shared ADAU1977 ASoC component.

## Important APIs/Data Structures
`adau1977_i2c_probe()` clones `adau1977_regmap_config`, sets 8-bit registers and values, initializes I2C regmap, and calls `adau1977_probe()`. The I2C ID table lists `adau1977`, `adau1978`, and `adau1979`.

## Control Flow
Driver registration is handled by `module_i2c_driver()`. Probe passes `i2c_get_match_data()` as the codec type and no mode-switch callback. All component, DAI, power, and regulator behavior is handled by `adau1977.c`.

## Dependencies
Depends on Linux I2C, module/device-table, regmap, ASoC, and local `adau1977.h`.

## Integration Points
Matches I2C modalias devices and feeds their type into the shared probe. It is the non-SPI entry point for boards using the ADAU1977 family.

## Risks
The ID table maps `"adau1979"` to `ADAU1978`, which may be an intentional compatibility alias or a source-level typo. There is no OF table in this I2C wrapper, so device-tree I2C matching depends on other mechanisms.

## Test/Build Signals
Build should link `adau1977_probe()` and `adau1977_regmap_config`. Runtime success requires I2C regmap creation and the core probe successfully enabling regulators/reset and registering the capture DAI.
