# Research: sources/linux/sound/soc/codecs/adau1781-i2c.c

## Purpose
Provides the I2C bus binding for ADAU1381/ADAU1781 codecs and connects I2C device discovery to the shared ADAU1781 ASoC component.

## Important APIs/Data Structures
`adau1781_i2c_probe()` clones `adau1781_regmap_config`, sets 8-bit values and 16-bit register addresses, initializes an I2C regmap, and calls `adau1781_probe()`. `adau1781_i2c_remove()` delegates common cleanup to `adau17x1_remove()`. I2C and OF match tables advertise `adau1381` and `adau1781`.

## Control Flow
The `module_i2c_driver()` helper registers the driver. On probe, match data is cast to `enum adau17x1_type`, the regmap is created with `devm_regmap_init_i2c()`, and the core codec probe registers the component/DAI. Remove only disables the optional MCLK through the common remove path.

## Dependencies
Depends on Linux I2C, module/device-table, regmap, ASoC headers, and local `adau1781.h` plus common ADAU17x1 remove symbols.

## Integration Points
Integrates with device tree compatibles `adi,adau1381` and `adi,adau1781`, I2C modalias IDs, and the shared `adau1781_probe()` implementation.

## Risks
The OF match entries do not set explicit `.data`; this relies on `i2c_get_match_data()` resolving from the I2C ID table or framework behavior. Passing `NULL` as `switch_mode` is correct for I2C but would not work for SPI-only mode switching.

## Test/Build Signals
Build should link against `adau1781_probe`, `adau1781_regmap_config`, and `adau17x1_remove`. Runtime probe success depends on regmap initialization and matching data selecting ADAU1381 or ADAU1781.
