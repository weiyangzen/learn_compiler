# Research: sources/linux/sound/soc/mediatek/mt8192/Makefile

## Purpose

This Makefile defines how the MT8192 ASoC audio platform driver is built. It groups the MT8192 AFE platform, clock, GPIO, ADDA, control, I2S, PCM, and TDM objects into one composite module target and separately enables the MT8192 machine driver when its Kconfig option is selected.

## Important APIs/Data Structures

The main build artifact is `snd-soc-mt8192-afe-y`, which aggregates the platform objects:

- `mt8192-afe-pcm.o` for the platform probe, memif/IRQ tables, runtime PM, and ALSA component registration.
- `mt8192-afe-clk.o` and `mt8192-afe-gpio.o` for shared clock and pinctrl helpers.
- `mt8192-dai-adda.o`, `mt8192-dai-i2s.o`, `mt8192-dai-pcm.o`, and `mt8192-dai-tdm.o` for DAI-specific registration and runtime configuration.
- `mt8192-afe-control.o` for shared rate transforms and per-DAI private allocation.

The module is selected through `obj-$(CONFIG_SND_SOC_MT8192) += snd-soc-mt8192-afe.o`. The board-level machine object is selected through `CONFIG_SND_SOC_MT8192_MT6359_RT1015_RT5682`.

## Control Flow

Kbuild first compiles each listed object and links them into `snd-soc-mt8192-afe.o` when `CONFIG_SND_SOC_MT8192` is enabled. The platform object's `module_platform_driver()` entry point then provides runtime registration once the kernel loads the module.

## Dependencies

This file depends on the Kbuild convention for composite objects and on Kconfig symbols that are not declared in this file. The object list assumes all named C files exist in the same directory and export or define the symbols consumed by `mt8192-afe-pcm.c`.

## Integration Points

The Makefile is the integration point between the MT8192 source split and the kernel build. It ensures helper modules such as clock, GPIO, controls, and DAI implementations are linked into the same platform driver rather than built as independent modules.

## Risks

Missing an object from `snd-soc-mt8192-afe-y` would create unresolved references during link or silently omit DAI registration callbacks. Adding a new DAI or helper C file requires updating this object list. The machine driver is gated independently, so enabling `CONFIG_SND_SOC_MT8192` alone builds the platform but not necessarily a complete board audio path.

## Test/Build Signals

A successful build of `CONFIG_SND_SOC_MT8192` should produce `snd-soc-mt8192-afe.o` without undefined symbols for the helper functions declared in `mt8192-afe-common.h`, `mt8192-afe-clk.h`, and `mt8192-afe-gpio.h`. Enabling the machine-driver Kconfig should additionally compile `mt8192-mt6359-rt1015-rt5682.o`.
