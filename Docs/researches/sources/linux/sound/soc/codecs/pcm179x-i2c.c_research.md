# Research: sources/linux/sound/soc/codecs/pcm179x-i2c.c

## Purpose
This file is the I2C bus wrapper for the common PCM179x ASoC DAC driver. It creates an I2C regmap and delegates codec registration to `pcm179x_common_init()`.

## Important APIs/Data Structures
The key function is `pcm179x_i2c_probe()`. It uses the common `pcm179x_regmap_config` and calls `pcm179x_common_init(&client->dev, regmap)`. Matching tables identify `ti,pcm1792a` and I2C ID `pcm179x`.

## Control Flow
On probe, the driver initializes a regmap through `devm_regmap_init_i2c()`. If regmap creation fails, it logs and returns the error. Otherwise, common initialization allocates private codec state and registers the component and DAI.

## Dependencies
This file depends on I2C, OF matching, regmap, module infrastructure, and `pcm179x.h`. All audio behavior is in `pcm179x.c`.

## Integration Points
The OF compatible is `ti,pcm1792a`; I2C modalias is `pcm179x`. Successful probe exposes the common DAI `pcm179x-hifi`.

## Risks
There is no remove hook because common init uses device-managed allocation and component registration. Any future common state that needs explicit flushing would require extending the bus wrapper as PCM1789 does.

## Test/Build Signals
Build signals include `module_i2c_driver(pcm179x_i2c_driver)` and I2C/OF device tables. Runtime signal is regmap allocation failure logging.
