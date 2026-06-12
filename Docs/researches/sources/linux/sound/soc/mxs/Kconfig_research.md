# Research: sources/linux/sound/soc/mxs/Kconfig

## Purpose
This Kconfig file defines the Freescale MXS ASoC menu and board-machine option for SGTL5000-based MXS audio.

## Important APIs/data structures
It declares `SND_MXS_SOC` as a tristate menuconfig and `SND_SOC_MXS_SGTL5000` as the SGTL5000 machine-driver option. `SND_MXS_SOC` selects `SND_SOC_GENERIC_DMAENGINE_PCM`; the SGTL5000 option selects `SND_SOC_SGTL5000`.

## Control flow
Kconfig selection is hierarchical: enabling `SND_MXS_SOC` opens the submenu, then `SND_SOC_MXS_SGTL5000` becomes available when I2C is present.

## Dependencies
`SND_MXS_SOC` depends on `ARCH_MXS || COMPILE_TEST` and `COMMON_CLK`. The machine driver depends on I2C and the base MXS SoC audio menu.

## Integration points
The symbols feed `sources/linux/sound/soc/mxs/Makefile`, which builds the SAIF CPU driver, MXS PCM DMA helper, and optional SGTL5000 machine driver.

## Risks
The base symbol selects generic dmaengine PCM, so driver build expectations include DMA engine support. The board option is tightly scoped to SGTL5000 codec designs.

## Test/build signals
Configuration tests should verify `SND_MXS_SOC=m/y` builds `snd-soc-mxs` and `snd-soc-mxs-pcm`, while `SND_SOC_MXS_SGTL5000` adds `snd-soc-mxs-sgtl5000`.
