# Research: sources/linux/sound/soc/codecs/src4xxx-i2c.c

## Purpose
This is the I2C bus glue for the TI SRC4XXX/SRC4392 ASoC codec core. It creates an I2C regmap and delegates all codec logic to `src4xxx_probe()`.

## Important APIs/data structures
The important API is `src4xxx_i2c_probe()`, which calls `devm_regmap_init_i2c(i2c, &src4xxx_regmap_config)` and passes the resulting regmap to the shared core. `src4xxx_i2c_ids` and `src4xxx_of_match` provide legacy and device-tree matching.

## Control flow
On I2C probe, the driver initializes regmap using the shared config from `src4xxx.c`/`src4xxx.h` and immediately invokes `src4xxx_probe()`. The optional `switch_mode` callback argument is passed as NULL, so this bus driver does not provide mode switching.

## Dependencies
It depends on Linux I2C, module device tables, regmap, and the shared `src4xxx.h` declarations.

## Integration points
I2C ID is `"src4392"` and OF compatible is `"ti,src4392"`. The registered I2C driver name is `"src4xxx"`. Integration is complete only with the core file, which exports `src4xxx_probe` and `src4xxx_regmap_config`.

## Risks
Because this file is thin, most risk sits in the core. Bus-level risk is limited to regmap initialization errors and the fact that the `switch_mode` hook is unused for I2C deployments.

## Test/build signals
Build signal is successful linkage against exported core symbols. Runtime signal is a matched SRC4392 I2C device reaching `src4xxx_probe()` and creating the two ASoC DAIs from the core.
