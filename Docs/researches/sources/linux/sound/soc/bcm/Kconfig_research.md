# Research: sources/linux/sound/soc/bcm/Kconfig

## Purpose
This Kconfig file defines Broadcom ASoC platform options for BCM2835 I2S, Broadcom Cygnus audio, and BCM63XX Whistler I2S. It exposes user-selectable symbols and selects common support where needed.

## Important APIs and Data Structures
- `SND_BCM2835_SOC_I2S` enables the BCM2835 I2S DAI and selects generic DMAengine PCM plus MMIO regmap support.
- `SND_SOC_CYGNUS` enables Broadcom Cygnus platform audio support.
- `SND_BCM63XX_I2S_WHISTLER` enables BCM63XX DSL/PON I2S support and selects MMIO regmap support.
- The `menu "Broadcom"` groups these choices under the ASoC platform menu.

## Control Flow
Kconfig evaluates architecture dependencies and user choices, then the adjacent Makefile uses enabled symbols to compile matching object aggregates. BCM2835 and Cygnus are gated by architecture or `COMPILE_TEST`; BCM63XX has no explicit architecture dependency in this file.

## Dependencies
The file depends on Kconfig symbols such as `ARCH_BCM2835`, `ARCH_BCM_CYGNUS`, and `COMPILE_TEST`. BCM2835 selects `SND_SOC_GENERIC_DMAENGINE_PCM` and `REGMAP_MMIO`; BCM63XX selects `REGMAP_MMIO`.

## Integration Points
`sources/linux/sound/soc/bcm/Makefile` consumes these symbols. Enabling BCM2835 builds `bcm2835-i2s.c`; enabling BCM63XX builds the Whistler I2S and PCM files as one aggregate module.

## Risks
BCM63XX does not select a generic PCM helper here because its PCM support is in a companion source not included in this work item. Configuration combinations can compile-test drivers without hardware-specific runtime validation. Missing codec/machine drivers outside this directory still prevent a complete sound card.

## Test and Build Signals
Build signals include visibility of symbols under the Broadcom ASoC menu, correct selection of `REGMAP_MMIO`, and successful module builds for `SND_BCM2835_SOC_I2S`, `SND_SOC_CYGNUS`, and `SND_BCM63XX_I2S_WHISTLER`.
