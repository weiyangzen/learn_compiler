# Research: sources/linux/sound/soc/codecs/pcm179x-spi.c

## Purpose
This file is the SPI bus wrapper for the common PCM179x ASoC DAC driver. It provides SPI regmap creation and delegates all codec behavior to `pcm179x_common_init()`.

## Important APIs/Data Structures
The key function is `pcm179x_spi_probe()`. It uses `devm_regmap_init_spi()` with `pcm179x_regmap_config`, then calls `pcm179x_common_init()`. Device matching includes OF compatible `ti,pcm1792a` and SPI IDs `pcm1792a` and `pcm179x`.

## Control Flow
Probe is linear: allocate regmap, report allocation failure if needed, otherwise invoke common init. The module SPI driver macro registers this probe function with the SPI core.

## Dependencies
The file depends on SPI, regmap, OF matching, module support, and `pcm179x.h`. The bus-independent codec controls, DAI, and regmap rules live in `pcm179x.c`.

## Integration Points
SPI devices matching `pcm1792a` or `pcm179x` bind here and expose the common `pcm179x-hifi` DAI. This gives the same codec implementation both I2C and SPI transports.

## Risks
As with the I2C wrapper, there is no explicit remove hook. That is acceptable for current devm-managed common state, but future asynchronous common resources would need cleanup integration. SPI mode, word size, and bus electrical assumptions are left to the SPI core and board description.

## Test/Build Signals
Build signals include `module_spi_driver(pcm179x_spi_driver)` and OF/SPI device tables. Runtime signal is the `Failed to allocate regmap` error before common init.
