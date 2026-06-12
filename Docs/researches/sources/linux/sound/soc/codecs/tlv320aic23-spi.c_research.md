# Research: sources/linux/sound/soc/codecs/tlv320aic23-spi.c

## Purpose
This file is the SPI transport wrapper for the shared TLV320AIC23 ALSA SoC codec driver. It configures the SPI device, creates an SPI regmap, and delegates codec registration to `tlv320aic23_probe()`.

## Important APIs/Data Structures
- `aic23_spi_probe()` sets `spi->mode` to `SPI_MODE_0`, runs `spi_setup()`, initializes an SPI regmap with `tlv320aic23_regmap`, and calls the common probe.
- `aic23_spi` is a `spi_driver` named `tlv320aic23`.
- The file consumes `tlv320aic23_regmap` and `tlv320aic23_probe()` declared in `tlv320aic23.h`.

## Control Flow
The SPI core invokes `aic23_spi_probe()` for matching devices. Probe forces SPI mode 0 before regmap setup. If SPI setup succeeds, all remaining codec initialization and ASoC registration happen through the shared AIC23 core.

## Dependencies
This wrapper depends on Linux SPI, regmap, module infrastructure, ASoC, and the shared AIC23 header/core. It does not define OF or ACPI matching locally.

## Integration Points
The SPI device name is `tlv320aic23`. Systems using SPI attach this wrapper to the shared AIC23 codec behavior and DAI/control/DAPM definitions in `tlv320aic23.c`.

## Risks
- The driver unconditionally overrides `spi->mode` to mode 0.
- There is no separate SPI ID/OF table in this file; matching depends on SPI device naming through platform setup.
- All audio behavior is out of file, so transport-specific failures surface during shared regmap access.

## Test/Build Signals
Compile with SPI, regmap, and ASoC. Runtime smoke tests should confirm SPI mode setup, regmap write success during common codec reset, and normal playback/capture through the shared AIC23 DAI.
