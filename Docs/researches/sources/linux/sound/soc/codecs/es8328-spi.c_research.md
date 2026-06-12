# Research: sources/linux/sound/soc/codecs/es8328-spi.c

## Purpose
`es8328-spi.c` is the SPI transport wrapper for the shared ES8328 codec core. It creates an SPI regmap for an `everest,es8328` device and delegates codec initialization to `es8328_probe()`.

## Important APIs/data structures
The local objects are `es8328_of_match[]`, `es8328_spi_probe()`, and `es8328_spi_driver`. The file depends on `es8328_regmap_config` and `es8328_probe()` exported by the common ES8328 implementation.

## Control flow
SPI probe constructs a regmap with `devm_regmap_init_spi(spi, &es8328_regmap_config)` and passes it to `es8328_probe(&spi->dev, ...)`. The SPI driver is registered through `module_spi_driver()`. No local power, DAI, DAPM, or control logic exists here.

## Dependencies
The wrapper depends on Linux SPI, regmap, module infrastructure, ASoC headers, and `es8328.h`. It requires the shared ES8328 core object to be available for linking.

## Integration points
The OF compatible is `everest,es8328`, and the SPI driver name is `es8328`. All ALSA-visible names, controls, supplies, and DAI registration come from `es8328.c`.

## Risks
Unlike the I2C wrapper, this file does not include an `es8388` compatible. Probe diagnostics are minimal because regmap or core-probe errors are propagated directly. Any bus-specific SPI constraints such as mode or max speed are expected to be handled by board data/device tree and are not encoded in this wrapper.

## Test/build signals
Build should validate SPI regmap support and linkage against the shared ES8328 exports. Runtime checks should confirm OF matching, SPI regmap creation, successful common component registration, and normal shared-core playback/capture behavior over SPI.
