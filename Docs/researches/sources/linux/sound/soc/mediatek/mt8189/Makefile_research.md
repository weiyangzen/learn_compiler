# Research: sources/linux/sound/soc/mediatek/mt8189/Makefile

## Purpose

This Makefile wires the MT8189 ALSA SoC driver objects into the kernel build. It adds the shared MediaTek common include path, defines the object list for the MT8189 AFE platform driver, and selects the optional NAU8825 machine driver object through Kconfig symbols.

## Important APIs and Data Structures

- `subdir-ccflags-y += -I$(srctree)/sound/soc/mediatek/common` makes common MediaTek AFE and sound-card headers visible to all sources in this directory.
- `snd-soc-mt8189-afe-objs` groups the platform-driver object files: PCM core, clock control, ADDA DAI, I2S DAI, PCM DAI, and TDM DAI.
- `obj-$(CONFIG_SND_SOC_MT8189)` builds the grouped platform object as `snd-soc-mt8189-afe.o`.
- `obj-$(CONFIG_SND_SOC_MT8189_NAU8825)` builds the board machine driver `mt8189-nau8825.o`.

## Control Flow

Kbuild evaluates the selected Kconfig symbols. If `CONFIG_SND_SOC_MT8189` is enabled, it compiles the listed MT8189 AFE objects and links them into the composite `snd-soc-mt8189-afe` module or built-in object. If `CONFIG_SND_SOC_MT8189_NAU8825` is enabled, Kbuild separately compiles and links the NAU8825 machine driver.

## Dependencies

The platform object list depends on source files named in this directory: `mt8189-afe-pcm.c`, `mt8189-afe-clk.c`, `mt8189-dai-adda.c`, `mt8189-dai-i2s.c`, `mt8189-dai-pcm.c`, and `mt8189-dai-tdm.c`. The include path depends on `sound/soc/mediatek/common`. Kconfig must define the two referenced symbols for the `obj-$()` conditions to resolve as intended.

## Integration Points

This file integrates the MT8189 AFE platform implementation with the kernel's ALSA SoC build. It is the build-time bridge between Kconfig selection and the runtime drivers that register AFE DAIs, clocks, memory interfaces, and the NAU8825 sound card.

## Risks

Missing objects in `snd-soc-mt8189-afe-objs` cause unresolved symbols at link time or absent DAI registration at runtime. A stale common include path can break every source in the directory. If new machine drivers or DAI source files are added without Makefile updates, Kconfig-visible features can compile incompletely or not at all.

## Test and Build Signals

The key build signal is a successful kernel or module build with `CONFIG_SND_SOC_MT8189=y/m`, producing `snd-soc-mt8189-afe`. Enabling `CONFIG_SND_SOC_MT8189_NAU8825` should additionally build `mt8189-nau8825`. Link-time absence of unresolved `mt8189_*` DAI or clock symbols indicates the object list is coherent.
