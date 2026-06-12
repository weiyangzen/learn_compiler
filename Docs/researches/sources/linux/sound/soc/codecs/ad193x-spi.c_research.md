# Research: sources/linux/sound/soc/codecs/ad193x-spi.c

## Purpose
This file is the SPI transport wrapper for AD193x-family codecs, including AD1933/AD1934 DAC-only variants. It adapts the shared AD193x regmap configuration to the SPI wire protocol and delegates codec registration to the common core.

## Important APIs/data structures
`ad193x_spi_probe()` copies `ad193x_regmap_config`, sets 8-bit values, 16-bit register transfers, read flag `0x09`, and write flag `0x08`, then calls `ad193x_probe()`. `ad193x_spi_id[]` maps device names to `enum ad193x_type`, including DAC-only `AD1933` and `AD1934`.

## Control flow
The module registers an SPI driver named `ad193x`. SPI probe reads the matched `spi_device_id`, creates a managed SPI regmap with AD193x SPI flags, and passes the regmap and variant type to the common codec core. The core decides whether to register capture-capable or playback-only DAI data.

## Dependencies
Dependencies are SPI, regmap SPI support, ASoC, and shared symbols from `ad193x.h`/`ad193x.c`.

## Integration points
SPI IDs include `ad193x`, `ad1933`, `ad1934`, `ad1938`, `ad1939`, and `adau1328`. These names drive module autoloading and select common-core behavior. The wrapper is bus-specific only; controls, DAPM, DAI ops, and register initialization live in `ad193x.c`.

## Risks
Wrong read/write flag masks or register width would corrupt SPI transactions. Variant IDs determine whether ADC controls/routes are added, so incorrect ID mapping can expose capture on DAC-only parts or hide ADCs on full codecs. The generic `ad193x` and `adau1328` IDs map to full `AD193X`, which assumes common register compatibility.

## Test/build signals
Build with SPI regmap and shared AD193x core. Runtime validation should probe each SPI ID, confirm register reads/writes through the configured SPI framing, and verify DAC-only IDs register playback-only DAI capabilities. Audio tests should reuse the common AD193x DAI format, sysclk, TDM, and rate cases.
