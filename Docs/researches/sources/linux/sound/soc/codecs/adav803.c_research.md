# Research: sources/linux/sound/soc/codecs/adav803.c

## Purpose
Provides the I2C bus binding for the ADAV803 codec and delegates codec behavior to the shared ADAV80x implementation.

## Important APIs/Data Structures
`adav803_probe()` initializes an I2C regmap from `adav80x_regmap_config` and calls `adav80x_bus_probe()`. The I2C ID table advertises `adav803`.

## Control Flow
The I2C driver is registered with `module_i2c_driver()`. Probe performs only bus-level regmap construction; shared component registration and runtime behavior happen in `adav80x.c`.

## Dependencies
Depends on Linux I2C, regmap, ASoC, module infrastructure, and local `adav80x.h`.

## Integration Points
Integrates I2C modalias `adav803` with the common ADAV80x component and its two DAIs.

## Risks
The file has no OF match table, so device-tree matching may require board code or I2C IDs. Any I2C-specific protocol mismatch would need adjustment to the shared regmap config.

## Test/Build Signals
Build should link common ADAV80x symbols. Runtime signals include regmap initialization and successful registration of the two shared ADAV80x DAIs.
