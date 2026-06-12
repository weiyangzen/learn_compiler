# Research: sources/linux/sound/soc/loongson/Makefile

## Purpose

This Makefile maps Loongson ASoC Kconfig symbols to common I2S, PCI I2S, platform I2S, AC97, and machine-card build objects.

## Important APIs and Data Structures

- PCI I2S combines `loongson_i2s_pci.o` and `loongson_dma.o`, plus the shared `snd-soc-loongson-i2s.o`.
- Platform I2S combines `loongson_i2s_plat.o`, plus the shared `snd-soc-loongson-i2s.o`.
- `loongson1_ac97.o` and `loongson_card.o` are selected independently.

## Control Flow

Kbuild emits the relevant composite objects according to `CONFIG_SND_SOC_LOONGSON_I2S_PCI`, `CONFIG_SND_SOC_LOONGSON_I2S_PLATFORM`, `CONFIG_SND_LOONGSON1_AC97`, and `CONFIG_SND_SOC_LOONGSON_CARD`.

## Dependencies

The Makefile depends on the local Kconfig symbols and the listed source files.

## Integration Points

It ensures both PCI and platform I2S bus drivers link against the shared DAI/PM implementation in `loongson_i2s.o`.

## Risks

The common I2S object may be built by either bus option; symbol exports must remain stable. The PCI path uses custom `loongson_dma.o`, while the platform path uses generic dmaengine PCM.

## Test and Build Signals

Selected configs should compile the expected object graph with no duplicate symbol or missing export errors for `loongson_i2s_dai` and `loongson_i2s_pm`.
