# Research: sources/linux/sound/soc/codecs/adav801.c

## Purpose
Provides the SPI bus binding for the ADAV801 codec and connects it to the shared ADAV80x ASoC implementation.

## Important APIs/Data Structures
`adav80x_spi_probe()` clones `adav80x_regmap_config`, sets SPI read flag mask `0x01`, initializes a SPI regmap, and calls `adav80x_bus_probe()`. The SPI ID table advertises `adav801`.

## Control Flow
`module_spi_driver()` registers the SPI driver. Probe is a thin transport adapter; all component controls, DAI behavior, PLL/sysclk logic, and DAPM topology are provided by `adav80x.c`.

## Dependencies
Depends on Linux SPI, regmap, ASoC, module infrastructure, and local `adav80x.h`.

## Integration Points
Integrates with SPI modalias `adav801` and the shared ADAV80x component/DAI registration path.

## Risks
The wrapper does not alter register bit widths, so it relies completely on the shared config matching the SPI protocol except for read flag. It has no OF table in this file.

## Test/Build Signals
Build should link `adav80x_bus_probe()` and `adav80x_regmap_config`. Runtime signal is successful SPI regmap creation followed by shared component registration.
