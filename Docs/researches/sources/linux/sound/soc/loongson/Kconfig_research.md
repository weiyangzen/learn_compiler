# Research: sources/linux/sound/soc/loongson/Kconfig

## Purpose

This Kconfig file declares Loongson ASoC machine, I2S bus, and Loongson-1 AC97 controller options.

## Important APIs and Data Structures

- `SND_SOC_LOONGSON_CARD` enables the generic Loongson sound card and selects PCI or platform I2S helpers when their bus support is present.
- `SND_SOC_LOONGSON_I2S_PCI` enables PCI I2S support and selects `REGMAP_MMIO`.
- `SND_SOC_LOONGSON_I2S_PLATFORM` enables platform/OF I2S support and selects `REGMAP_MMIO` plus generic dmaengine PCM.
- `SND_LOONGSON1_AC97` enables Loongson1 AC97 support and selects AC97 codec, generic dmaengine PCM, and MMIO regmap support.

## Control Flow

Kconfig exposes nested Loongson I2S options under a `Loongson` menu, then an AC97 option outside that menu.

## Dependencies

Most I2S symbols depend on `LOONGARCH || COMPILE_TEST`; PCI I2S also depends on `PCI`; AC97 depends on `LOONGSON1_APB_DMA`.

## Integration Points

These symbols drive the local Makefile to compile card, common I2S, PCI/platform bus glue, custom PCI DMA, and AC97 controller objects.

## Risks

Automatic `select` of bus-specific I2S from the card option can change which objects build based on global PCI/OF configuration. AC97 is tied to a separate Loongson1 APB DMA dependency.

## Test and Build Signals

Configuring each symbol should produce the expected modules: `snd-soc-loongson-card`, `snd-soc-loongson-i2s-pci`, `snd-soc-loongson-i2s-plat`, common `snd-soc-loongson-i2s`, and/or `loongson1_ac97`.
