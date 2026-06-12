# Research: sources/linux/sound/soc/codecs/pcm512x-spi.c

## Purpose
This file is the SPI wrapper for PCM512x-family DACs. It initializes a SPI-backed regmap and delegates all codec behavior to the shared PCM512x core.

## Important APIs/data structures
- `pcm512x_spi_probe()` calls `devm_regmap_init_spi()` with `pcm512x_regmap` and then `pcm512x_probe()`.
- `pcm512x_spi_remove()` calls `pcm512x_remove()`.
- `pcm512x_spi_id[]` and `pcm512x_of_match[]` cover PCM5121/5122, PCM5141/5142, and PCM5242.
- `pcm512x_spi_driver` uses shared runtime PM ops via `pm_ptr(&pcm512x_pm_ops)`.

## Control flow
SPI match triggers probe, probe creates regmap, shared probe performs reset, regulator/clock setup, component registration, and runtime PM setup. Remove delegates core cleanup.

## Dependencies
The wrapper depends on SPI, regmap SPI support, module infrastructure, and `pcm512x.h`. It requires the shared PCM512x core for all exported symbols and behavior.

## Integration points
Firmware integration uses SPI IDs and OF compatibles. ASoC integration is indirect through `pcm512x_probe()` and the shared DAI/component.

## Risks
Variant coverage is narrower than I2C in this file; TAS575x IDs are not present here. Any SPI protocol incompatibility would surface as regmap initialization or reset failure in the core.

## Test/build signals
Build validates core symbol linkage and PM ops availability. Runtime signals are successful SPI regmap creation, reset in core probe, component registration, and cleanup through `pcm512x_remove()`.
