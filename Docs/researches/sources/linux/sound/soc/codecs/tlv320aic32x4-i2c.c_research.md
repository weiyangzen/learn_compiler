# Research: sources/linux/sound/soc/codecs/tlv320aic32x4-i2c.c

## Purpose
`tlv320aic32x4-i2c.c` is the I2C transport wrapper for the shared TLV320AIC32x4/TLV320AIC32x6/TAS2505 ASoC codec driver. It creates an I2C regmap with the bus-specific register format and delegates actual codec registration to `aic32x4_probe()`.

## Important APIs/Data Structures
- `aic32x4_i2c_probe()` initializes `aic32x4_regmap_config` for 8-bit I2C register and value fields.
- `aic32x4_i2c_remove()` calls the shared remove helper.
- `aic32x4_i2c_id[]` maps legacy I2C IDs to `enum aic32x4_type`.
- `aic32x4_of_id[]` maps OF compatibles to the same type values.
- `aic32x4_i2c_driver` is registered by `module_i2c_driver()`.

## Control Flow
When the I2C core matches the driver, probe copies the shared regmap configuration, sets 8-bit register/value widths, creates a devm I2C regmap, obtains the model type from match data, and calls `aic32x4_probe(&i2c->dev, regmap, type)`. Remove simply calls `aic32x4_remove()` so the shared driver can disable supplies.

## Dependencies
- I2C driver core and module tables.
- Regmap I2C backend.
- Device-tree matching through `linux/of.h`.
- Shared declarations and model enum from `tlv320aic32x4.h`.

## Integration Points
- Provides module aliases for `tlv320aic32x4`, `tlv320aic32x6`, and `tas2505`.
- Accepts OF compatibles `ti,tlv320aic32x4`, `ti,tlv320aic32x6`, and `ti,tas2505`.
- Shares all component, DAPM, DAI, regulator, GPIO reset, and clock behavior with `tlv320aic32x4.c`.

## Risks
- Match-data availability is assumed; missing or mismatched firmware/device IDs can pass an unintended type value.
- Regmap creation errors are not handled locally but are propagated by the shared probe's `IS_ERR(regmap)` check.
- Transport-specific bugs are hard to isolate because the wrapper is intentionally thin.

## Test/Build Signals
- Build requires `CONFIG_I2C` and the shared AIC32x4 codec object.
- Successful boot should bind an I2C device with driver name `tlv320aic32x4`.
- Runtime signals are a registered ASoC component/DAI and successful register I/O through the I2C regmap.
