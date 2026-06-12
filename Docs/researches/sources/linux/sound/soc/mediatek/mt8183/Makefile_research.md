# Research: sources/linux/sound/soc/mediatek/mt8183/Makefile

## Purpose
This Makefile defines how the MT8183 MediaTek ASoC platform and machine drivers are built. It groups the AFE core and DAI implementation files into one platform driver object and exposes separate machine-driver objects behind board-specific Kconfig symbols.

## Important APIs and data structures
The key build variable is `snd-soc-mt8183-afe-y`, which aggregates `mt8183-afe-pcm.o`, `mt8183-afe-clk.o`, `mt8183-dai-i2s.o`, `mt8183-dai-tdm.o`, `mt8183-dai-pcm.o`, `mt8183-dai-hostless.o`, and `mt8183-dai-adda.o`. `obj-$(CONFIG_SND_SOC_MT8183)` emits the aggregate object as `snd-soc-mt8183-afe.o`. Board machine drivers are selected by `CONFIG_SND_SOC_MT8183_MT6358_TS3A227E_MAX98357A` and `CONFIG_SND_SOC_MT8183_DA7219_MAX98357A`.

## Control flow
Kbuild compiles the platform-driver members into the `snd-soc-mt8183-afe` composite when `CONFIG_SND_SOC_MT8183` is enabled. The two machine drivers are compiled independently when their config symbols are enabled, allowing one AFE platform module to serve multiple card variants.

## Dependencies
The aggregate object depends on the core AFE PCM file, clock helper, and all listed DAI files being mutually link-compatible. The board objects depend on the aggregate platform driver at runtime through DAI names, not through this Makefile variable.

## Integration points
This file is the build-time integration point for MT8183 AFE sub-DAIs. Adding a new MT8183 DAI implementation requires adding its object to `snd-soc-mt8183-afe-y` and registering it from the AFE probe path. Adding a new board card requires a new `obj-$(CONFIG_...)` line.

## Risks
If a DAI source is removed from `snd-soc-mt8183-afe-y` while the core probe still calls its registration function, the aggregate driver will fail to link. If a board driver is built without the platform driver configuration, it may compile but cannot bind to the required CPU DAIs at runtime.

## Test and build signals
The relevant build signal is successful compilation and linkage of `snd-soc-mt8183-afe.o` plus whichever board object is enabled. Runtime module/card registration then verifies that the Makefile included all DAI implementations expected by `mt8183-afe-pcm.c`.
