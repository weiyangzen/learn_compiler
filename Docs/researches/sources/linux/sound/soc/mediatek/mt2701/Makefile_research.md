# Research: sources/linux/sound/soc/mediatek/mt2701/Makefile

## Purpose
This Makefile declares how the MT2701 MediaTek ASoC platform and machine drivers are built by Kbuild.

## Important APIs/Data Structures
- `snd-soc-mt2701-afe-y` combines `mt2701-afe-pcm.o` and `mt2701-afe-clock-ctrl.o` into the platform driver object.
- `obj-$(CONFIG_SND_SOC_MT2701)` builds the combined AFE platform module.
- `obj-$(CONFIG_SND_SOC_MT2701_CS42448)` and `obj-$(CONFIG_SND_SOC_MT2701_WM8960)` build the CS42448 and WM8960 machine drivers.

## Control Flow
Kbuild includes the AFE platform pieces when `CONFIG_SND_SOC_MT2701` is enabled. Machine drivers are independent config-gated objects that bind through device tree compatible strings at runtime.

## Dependencies
The Makefile depends on Kconfig symbols for MT2701 platform support and the two codec-specific machine drivers. The platform object depends on both PCM and clock-control source files being compiled together.

## Integration Points
This is the build integration point between the source files in this directory and the Linux sound subsystem build. It ensures the AFE core and clock code are linked into one platform driver object.

## Risks
Missing one object from `snd-soc-mt2701-afe-y` would leave unresolved symbols between PCM and clock code. Enabling a machine driver without platform support may compile but would not produce a usable sound card at runtime.

## Test/Build Signals
Relevant signals are Kbuild success for `CONFIG_SND_SOC_MT2701`, `CONFIG_SND_SOC_MT2701_CS42448`, and `CONFIG_SND_SOC_MT2701_WM8960`, plus module/object presence for the selected configurations.
