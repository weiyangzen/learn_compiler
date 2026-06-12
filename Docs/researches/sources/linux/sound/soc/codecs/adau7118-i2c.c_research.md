# Research: sources/linux/sound/soc/codecs/adau7118-i2c.c

## Purpose
Provides the I2C-controlled binding for the ADAU7118 8-channel PDM-to-I2S/TDM converter.

## Important APIs/Data Structures
Defines ADAU7118 register defaults and `adau7118_regmap_config` with 8-bit registers/values, maple cache, reset register marked volatile, and max register `ADAU7118_REG_RESET`. `adau7118_probe_i2c()` initializes the regmap and calls `adau7118_probe()` with `hw_mode = false`.

## Control Flow
The I2C driver is registered with `module_i2c_driver()`. Probe creates the regmap, reports regmap initialization errors, then delegates to the common driver, which performs soft reset, property parsing, regulator setup, and component registration.

## Dependencies
Depends on Linux I2C, regmap, module infrastructure, and local `adau7118.h` register definitions.

## Integration Points
Matches OF compatible `adi,adau7118` and I2C ID `adau7118`. Supplies the register cache and software-control path used by `adau7118.c`.

## Risks
Only the reset register is volatile; if hardware changes other status-like fields, cache behavior may hide them. Regmap defaults must match reset values because the common driver starts in cache-only mode after reset/setup.

## Test/Build Signals
Build should resolve ADAU7118 register macros and common probe. Runtime signals include successful I2C regmap init, soft reset through register `0x12`, regulator acquisition, and capture DAI registration.
