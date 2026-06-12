# Research: sources/linux/sound/soc/codecs/adau1761-i2c.c

## Purpose
This file is the I2C transport wrapper for ADAU1361, ADAU1461, ADAU1761, and ADAU1961 codec variants. It creates the bus-specific regmap, delegates probe to the shared ADAU1761/17x1 core, and delegates remove to the shared cleanup helper.

## Important APIs/data structures
`adau1761_i2c_probe()` copies `adau1761_regmap_config`, sets `val_bits = 8` and `reg_bits = 16`, initializes an I2C regmap, and calls `adau1761_probe()` with variant data from match data plus no switch-mode callback. `adau1761_i2c_remove()` calls `adau17x1_remove()`. Device IDs map `adau1361` and `adau1961` to `ADAU1361`, and `adau1461`/`adau1761` to `ADAU1761`.

## Control flow
The I2C driver registers under name `adau1761`. On probe it prepares the regmap and hands off to the common codec core. On remove it invokes common removal. OF match tables provide compatible strings for all four variants.

## Dependencies
Dependencies are I2C, regmap, module/device table infrastructure, ASoC, and declarations from `adau1761.h`. The shared implementation is outside this work item but is required for linking.

## Integration points
This wrapper binds I2C IDs and OF compatibles `adi,adau1361`, `adi,adau1461`, `adi,adau1761`, and `adi,adau1961`. It integrates with the common `adau1761_probe()` transport abstraction by passing `NULL` for bus mode switching.

## Risks
Like other wrappers, it relies on variant match data falling back correctly for ID-table matches. Incorrect variant mapping changes exposed controls and routing in the common core. The 16-bit register address/8-bit value configuration must match the I2C protocol.

## Test/build signals
Build with the shared ADAU1761 core. Runtime validation should probe all four I2C IDs/OF compatibles, verify common-core component registration, confirm remove calls shared cleanup, and exercise basic regmap reads/writes through 16-bit register addresses.
