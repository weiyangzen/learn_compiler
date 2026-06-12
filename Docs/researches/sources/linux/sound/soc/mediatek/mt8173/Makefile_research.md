# Research: sources/linux/sound/soc/mediatek/mt8173/Makefile

## Purpose
This Makefile selects MT8173 ASoC platform and machine driver objects. It builds the core MT8173 AFE PCM platform and four optional machine cards for common codec combinations.

## Important APIs/data structures
- `obj-$(CONFIG_SND_SOC_MT8173)` builds `mt8173-afe-pcm.o`.
- `obj-$(CONFIG_SND_SOC_MT8173_MAX98090)` builds `mt8173-max98090.o`.
- `obj-$(CONFIG_SND_SOC_MT8173_RT5650)` builds `mt8173-rt5650.o`.
- `obj-$(CONFIG_SND_SOC_MT8173_RT5650_RT5514)` builds `mt8173-rt5650-rt5514.o`.
- `obj-$(CONFIG_SND_SOC_MT8173_RT5650_RT5676)` builds `mt8173-rt5650-rt5676.o`.

## Control flow
Kbuild includes each object according to its configuration symbol. Unlike newer MT2701/MT6797/MT7986 Makefiles in this subset, the platform driver is a single object rather than a composite object.

## Dependencies
The selected source files depend on MT8173 AFE common definitions, common ASoC/MediaTek helpers, and the corresponding external codec drivers.

## Integration points
The platform object registers MT8173 CPU DAIs. The machine objects bind those DAIs to board-specific codecs such as MAX98090, RT5650, RT5514, and RT5676.

## Risks
- Machine support can be enabled independently at build time, but runtime card creation still requires compatible platform and codec devices in DT.
- Since only the Makefile and common header are in this work item, platform/machine implementation details are outside this report's source scope.

## Test/build signals
Kernel builds with each `CONFIG_SND_SOC_MT8173*` option verify object selection. Runtime validation requires a matching board DT and codec drivers so the selected machine card can register.
