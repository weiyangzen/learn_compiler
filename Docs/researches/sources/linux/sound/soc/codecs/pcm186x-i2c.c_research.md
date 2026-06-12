# Research: sources/linux/sound/soc/codecs/pcm186x-i2c.c

## Purpose
This file is the I2C interface driver for the TI PCM186x universal audio ADC family. It binds I2C/OF device IDs to chip types, creates an I2C regmap, and delegates common codec setup to `pcm186x_probe()`.

## Important APIs/Data Structures
The match tables map `ti,pcm1862`, `ti,pcm1863`, `ti,pcm1864`, and `ti,pcm1865` to enum values `PCM1862` through `PCM1865`. `pcm186x_i2c_probe()` gets the matched type with `i2c_get_match_data()`, captures `i2c->irq`, initializes regmap with `pcm186x_regmap`, and calls `pcm186x_probe(&i2c->dev, type, irq, regmap)`.

## Control Flow
Probe is the only substantive flow. Matching selects the device type, regmap is allocated for the I2C transport, and the common PCM186x implementation receives device, type, IRQ, and regmap to finish registration. The module I2C driver macro wires this into kernel driver binding.

## Dependencies
This file depends on I2C, module infrastructure, and the local `pcm186x.h` common-driver interface. It relies on common definitions not in this work item: the `enum pcm186x_type`, `pcm186x_regmap`, and `pcm186x_probe()`.

## Integration Points
The OF and I2C ID tables are the board binding surface for four PCM186x variants. The IRQ line is forwarded to the common implementation, so interrupt behavior is centralized outside this file.

## Risks
Because `i2c_get_match_data()` is cast through `uintptr_t` to an enum, table data must remain valid for both OF and I2C matching. This wrapper does not log regmap allocation failures, returning the raw error. Behavioral analysis of actual ADC controls requires the common PCM186x files, which are intentionally outside this work item.

## Test/Build Signals
Build signals include `module_i2c_driver(pcm186x_i2c_driver)` and I2C/OF device tables. Runtime signals are limited here to regmap allocation failure and whatever `pcm186x_probe()` returns.
