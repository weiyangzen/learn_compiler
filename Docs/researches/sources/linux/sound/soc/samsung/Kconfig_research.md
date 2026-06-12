# Research: sources/linux/sound/soc/samsung/Kconfig

## Purpose
This Kconfig file defines the Samsung ASoC driver menu, core controller symbols, and board-machine driver symbols for Samsung audio support.

## Important APIs/data structures
The top-level `SND_SOC_SAMSUNG` menu depends on Samsung/Exynos platforms or `COMPILE_TEST`, requires `COMMON_CLK`, and selects `SND_SOC_GENERIC_DMAENGINE_PCM`. Controller symbols are `SND_SAMSUNG_PCM`, `SND_SAMSUNG_SPDIF`, and `SND_SAMSUNG_I2S`. Machine symbols include SMDK WM8994, SMDK S/PDIF, SMDK WM8994 PCM, Speyside, Tobermory, Bells, Lowland, Littlemill, Snow, Odroid, Arndale, TM2 WM5110, Aries WM8994, and Midas WM1811.

## Control flow
Kconfig has no runtime control flow. At configuration time, enabling board symbols selects required controller and codec symbols, which then drive object inclusion through the Samsung Makefile.

## Dependencies
Dependencies include platform architecture symbols, `I2C`, `SPI_MASTER`, `MFD_WM8994`, `MFD_ARIZONA`, `MFD_WM5102`, `MFD_WM5110`, `IIO`, `EXTCON`, `GPIOLIB`, and codec symbols such as WM8994, WM5100, WM5102, WM5110, WM9081, MAX98090, MAX98095, and RT5631.

## Integration points
The symbols are consumed by `sources/linux/sound/soc/samsung/Makefile`. Board drivers rely on these selects to ensure their referenced CPU DAIs, codec drivers, and helper components are present.

## Risks
Some board drivers mutate static card/link data, so build-time selection of multiple machine drivers is fine, but runtime multi-instance behavior still depends on each driver. `COMPILE_TEST` broadens build coverage but does not prove the platform clocks, GPIOs, IIO, or extcon resources exist.

## Test/build signals
Useful signals are `allyesconfig`/`allmodconfig` compile coverage for each symbol and targeted builds with individual machine configs enabled. Missing selects usually surface as undefined symbol or unresolved module dependency errors.
