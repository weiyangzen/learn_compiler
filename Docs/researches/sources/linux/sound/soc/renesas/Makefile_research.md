# Research: sources/linux/sound/soc/renesas/Makefile

## Purpose

`Makefile` maps Renesas ASoC Kconfig symbols to build objects for legacy SuperH drivers, R-Car subdirectory drivers, board machine drivers, and RZ/G2L support.

## Important APIs/Data Structures

- `snd-soc-dma-sh7760-y`, `snd-soc-hac-y`, `snd-soc-ssi-y`, `snd-soc-fsi-y`, and `snd-soc-siu-y` define composite module contents.
- `obj-$(CONFIG_SND_SOC_RCAR) += rcar/` descends into the R-Car directory.
- Board modules include `snd-soc-sh7760-ac97.o` and `snd-soc-migor.o`.
- `snd-soc-rz-ssi-y` builds `rz-ssi.o`.

## Control Flow

Kbuild evaluates this file after Kconfig selection. Enabled symbols append objects or subdirectories to the build.

## Dependencies

Object inclusion depends on Renesas Kconfig symbols such as `SND_SOC_PCM_SH7760`, `SND_SOC_SH4_HAC`, `SND_SOC_SH4_FSI`, `SND_SOC_SH4_SIU`, `SND_SOC_RCAR`, `SND_SH7760_AC97`, `SND_SIU_MIGOR`, and `SND_SOC_RZ`.

## Integration Points

This file connects Renesas ASoC configuration choices to compiled drivers and delegates R-Car-specific object selection to `renesas/rcar/Makefile`.

## Risks

Kconfig/Makefile symbol drift can cause selected drivers not to build or unselected drivers to build. Composite module names are externally visible as module names and should remain stable.

## Test/Build Signals

Build signals are visible in `make V=1`: enabling each config should compile and link its expected `.o` files, and enabling `SND_SOC_RCAR` should recurse into `sound/soc/renesas/rcar`.
