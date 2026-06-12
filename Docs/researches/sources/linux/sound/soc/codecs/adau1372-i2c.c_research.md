# Research: sources/linux/sound/soc/codecs/adau1372-i2c.c

## Purpose
This file is the I2C transport wrapper for the ADAU1372 codec. It creates an I2C regmap using the shared ADAU1372 register configuration and delegates all codec behavior to `adau1372_probe()`.

## Important APIs/data structures
The important objects are `adau1372_i2c_probe()`, `adau1372_i2c_ids[]`, and `adau1372_i2c_driver`. Probe calls `devm_regmap_init_i2c(client, &adau1372_regmap_config)` and passes `NULL` for the optional bus-specific `switch_mode` callback.

## Control flow
The module registers an I2C driver named `adau1372`. On probe, it creates a managed regmap and invokes the shared codec probe. The common core handles clocks, powerdown GPIO, regcache state, controls, DAPM, and DAI registration.

## Dependencies
Dependencies are I2C, regmap, module/device table support, ASoC headers, and exported declarations from `adau1372.h`.

## Integration points
The driver binds to I2C ID `adau1372` and OF matches exported as `adau1372_of_match` from the common core. It integrates with the shared DAI named `adau1372`.

## Risks
All functional behavior depends on the shared core and on the regmap config matching the I2C protocol. Unlike the SPI wrapper, no mode-switch callback is needed; using this wrapper for a board wired in SPI mode would not perform the required bus-mode sequence.

## Test/build signals
Build with I2C, regmap, and the ADAU1372 core. Runtime signals are successful I2C probe, valid regmap access with the shared config, common-core component registration, and audio stream operation through the `adau1372` DAI.
