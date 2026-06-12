# Research: sources/linux/sound/soc/codecs/tlv320aic3x-i2c.c

## Purpose
`tlv320aic3x-i2c.c` is the I2C bus glue for the shared TLV320AIC3x ASoC codec driver. It creates the I2C regmap, maps I2C/OF IDs to codec models, and delegates all codec behavior to `aic3x_probe()`.

## Important APIs/Data Structures
- `aic3x_i2c_id[]` lists `tlv320aic3x`, `tlv320aic33`, `tlv320aic3007`, `tlv320aic3104`, and `tlv320aic3106`.
- `aic3x_i2c_probe()` configures 8-bit register and value fields for the shared regmap.
- `aic3x_i2c_remove()` calls `aic3x_remove()`.
- `aic3x_of_id[]` provides OF compatible strings.
- `aic3x_i2c_driver` is registered with `module_i2c_driver()`.

## Control Flow
The I2C core matches a device, probe copies `aic3x_regmap`, sets I2C register/value widths, creates a devm regmap, obtains match data, and calls `aic3x_probe()`. Remove calls the shared remove helper, mainly to leave reset asserted when appropriate.

## Dependencies
- I2C core, OF matching, and regmap I2C backend.
- Shared symbols declared in `tlv320aic3x.h`.
- The common codec object must export `aic3x_regmap`, `aic3x_probe()`, and `aic3x_remove()`.

## Integration Points
- Provides module aliases for legacy I2C modalias matching.
- Shares DAI, DAPM, regulator, GPIO, PLL, and model-specific behavior from `tlv320aic3x.c`.
- Machine drivers see the common `tlv320aic3x-hifi` DAI after this wrapper binds.

## Risks
- OF match table entries do not carry `.data`, so OF-only matches can pass zero model data unless the driver core supplies I2C ID fallback; that means generic AIC3X behavior may be selected.
- Regmap initialization errors are left for the shared probe to detect.
- Transport wrapper has no device ID sanity check.

## Test/Build Signals
- Build requires I2C and the shared AIC3x codec driver.
- Successful binding registers an ASoC component named through the shared driver and a `tlv320aic3x-hifi` DAI.
- Runtime validation is successful I2C register sync during bias-on and audio playback/capture.
