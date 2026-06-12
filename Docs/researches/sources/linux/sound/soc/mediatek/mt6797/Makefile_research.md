# Research: sources/linux/sound/soc/mediatek/mt6797/Makefile

## Purpose
This Makefile declares the MT6797 ASoC platform-driver object composition and the optional MT6351 machine driver.

## Important APIs/Data Structures
- `snd-soc-mt6797-afe-y` links `mt6797-afe-pcm.o`, `mt6797-afe-clk.o`, `mt6797-dai-pcm.o`, `mt6797-dai-hostless.o`, and `mt6797-dai-adda.o`.
- `obj-$(CONFIG_SND_SOC_MT6797)` builds the combined AFE platform driver.
- `obj-$(CONFIG_SND_SOC_MT6797_MT6351)` builds the MT6797/MT6351 machine driver.

## Control Flow
Kbuild compiles all DAI modules into the platform object when MT6797 support is selected. The machine driver is separately gated and binds at runtime through device tree.

## Dependencies
The platform driver depends on all listed DAI registration functions being available in the combined object. Kconfig symbols control object inclusion.

## Integration Points
This is the build-level integration for MT6797 AFE, clock, ADDA, PCM, hostless, and machine-driver code.

## Risks
Removing a DAI object from the platform composite would break registration callback references in `mt6797-afe-pcm.c`. Enabling the machine driver without a matching platform node yields no working sound card.

## Test/Build Signals
Build success under `CONFIG_SND_SOC_MT6797` and `CONFIG_SND_SOC_MT6797_MT6351` confirms object composition and symbol linkage.
