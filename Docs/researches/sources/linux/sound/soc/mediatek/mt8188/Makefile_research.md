# Research: sources/linux/sound/soc/mediatek/mt8188/Makefile

## Purpose
This Makefile defines how the MT8188 ALSA SoC platform and machine driver objects are built by Kbuild.

## Important APIs/Data Structures
- `snd-soc-mt8188-afe-y` lists platform-driver object files that compose `snd-soc-mt8188-afe.o`: clock, PCM core, audsys clock, ADDA, DMIC, ETDM, and PCM DAI objects.
- `obj-$(CONFIG_SND_SOC_MT8188)` builds the MT8188 AFE platform object when the platform Kconfig option is enabled.
- `obj-$(CONFIG_SND_SOC_MT8188_MT6359)` builds the `mt8188-mt6359.o` machine driver when its Kconfig option is enabled.

## Control Flow
There is no runtime control flow. Kbuild evaluates the configuration variables and compiles/links the listed objects into kernel modules or built-in objects depending on config state.

## Dependencies
The Makefile depends on Linux kernel Kbuild syntax and the existence of the listed `.c` files that produce matching `.o` files in the same MT8188 directory.

## Integration Points
This file integrates MT8188 audio source files into the kernel sound/soc/mediatek build. It is separate from the MT8186 files but follows the same MediaTek AFE platform/machine split: one platform object gated by `CONFIG_SND_SOC_MT8188` and one machine object gated by a board/codec-specific option.

## Risks
If a source file is renamed or a new required DAI object is not added to `snd-soc-mt8188-afe-y`, the platform driver may compile without needed functionality or fail to link. Kconfig symbol mismatch would prevent the intended objects from being built.

## Test/Build Signals
Build signals are `CONFIG_SND_SOC_MT8188` producing `snd-soc-mt8188-afe.o` from all listed platform objects, and `CONFIG_SND_SOC_MT8188_MT6359` producing `mt8188-mt6359.o`. There are no direct runtime signals in this Makefile.
