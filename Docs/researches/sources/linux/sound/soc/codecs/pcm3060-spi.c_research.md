# Research: sources/linux/sound/soc/codecs/pcm3060-spi.c

## Purpose
This file is the SPI transport wrapper for the PCM3060 codec. It mirrors the I2C wrapper but uses `devm_regmap_init_spi()` and SPI device tables.

## Important APIs/data structures
- `pcm3060_spi_probe()` allocates `struct pcm3060_priv`, stores it with `spi_set_drvdata()`, initializes the SPI regmap, and calls `pcm3060_probe()`.
- `pcm3060_spi_id[]` provides the `pcm3060` SPI modalias.
- `pcm3060_of_match[]` matches `ti,pcm3060` when OF is enabled.
- `pcm3060_spi_driver` binds probe, ID table, and OF match table.

## Control flow
The SPI core calls probe, the wrapper allocates state and regmap, and all subsequent component behavior is delegated to the shared PCM3060 probe. Errors from allocation or regmap creation short-circuit probe.

## Dependencies
The file depends on Linux SPI, regmap SPI, module, ASoC headers, and `pcm3060.h`. It requires `pcm3060.c` for the exported regmap config and shared probe.

## Integration points
The wrapper integrates with firmware through the SPI ID table and `ti,pcm3060` compatible. It integrates with ASoC by passing a populated private object and regmap to the shared core.

## Risks
No remove callback exists, so future non-devm shared resources would require wrapper changes. As with the I2C wrapper, private-state allocation lives in the bus file while the core consumes it, so struct ownership must remain coordinated.

## Test/build signals
Runtime success is SPI device match, SPI regmap creation, soft reset in the core, and component/DAI registration. Build requires SPI and the PCM3060 core.
