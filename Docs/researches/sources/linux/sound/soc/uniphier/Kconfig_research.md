# Research: sources/linux/sound/soc/uniphier/Kconfig

## Purpose
This Kconfig fragment defines the UniPhier ASoC driver menu and build-time options for the AIO CPU DAI, LD11/LD20 machine/device support, PXs2 support, and the internal EVEA codec.

## Important APIs/Data Structures
The important symbols are `SND_SOC_UNIPHIER_AIO`, `SND_SOC_UNIPHIER_LD11`, `SND_SOC_UNIPHIER_PXS2`, and `SND_SOC_UNIPHIER_EVEA_CODEC`. The AIO option selects `REGMAP_MMIO` and `SND_SOC_COMPRESS`; LD11 and PXs2 select the shared AIO option; EVEA selects `REGMAP_MMIO`.

## Control Flow
There is no runtime control flow. Kconfig dependency flow places all options under a `UniPhier` menu that depends on `ARCH_UNIPHIER || COMPILE_TEST`, and selecting SoC-specific device drivers automatically selects the shared AIO driver.

## Dependencies
The menu depends on UniPhier architecture support or compile-test builds. The AIO driver depends on compressed audio support and MMIO regmap support through `select`.

## Integration Points
The symbols are consumed by the UniPhier Makefile to build `snd-soc-uniphier-aio-cpu.o`, `snd-soc-uniphier-aio-ld11.o`, `snd-soc-uniphier-aio-pxs2.o`, and `snd-soc-uniphier-evea.o`.

## Risks
Because LD11/PXs2 select AIO, AIO build issues affect all SoC-specific options. `COMPILE_TEST` broadens build exposure, so missing generic dependencies would be caught on non-UniPhier architectures.

## Test/Build Signals
Config visibility under `ARCH_UNIPHIER` or `COMPILE_TEST` is the primary signal. Build testing should verify that enabling LD11 or PXs2 pulls in AIO, and enabling EVEA pulls in MMIO regmap support.
