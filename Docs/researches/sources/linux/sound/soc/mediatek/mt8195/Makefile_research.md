# Research: sources/linux/sound/soc/mediatek/mt8195/Makefile

## Purpose

This Makefile defines how the MT8195 ASoC platform and machine drivers are built. It groups the MT8195 AFE platform implementation into one composite object and exposes the separate MT8195-MT6359 machine driver object behind its own Kconfig symbol.

## Important APIs/Data Structures

- `snd-soc-mt8195-afe-y` lists the object files linked into the composite `snd-soc-mt8195-afe.o` platform driver.
- `obj-$(CONFIG_SND_SOC_MT8195) += snd-soc-mt8195-afe.o` builds the AFE platform driver when MT8195 SoC audio support is enabled.
- `obj-$(CONFIG_SND_SOC_MT8195_MT6359) += mt8195-mt6359.o` builds the board-level machine driver for MT8195 with MT6359 when selected.

## Control Flow

There is no runtime control flow. At kernel build time, Kbuild expands `snd-soc-mt8195-afe-y` into a single linked platform-driver object containing clock registration, AFE clock control, PCM support, ADDA DAI support, ETDM DAI support, and PCM DAI support. Kconfig symbols decide whether the platform composite object and the machine driver are compiled into the kernel or module.

## Dependencies

The composite platform driver depends on `mt8195-audsys-clk.o`, `mt8195-afe-clk.o`, `mt8195-afe-pcm.o`, `mt8195-dai-adda.o`, `mt8195-dai-etdm.o`, and `mt8195-dai-pcm.o`. The machine-driver entry depends on `mt8195-mt6359.o` and the corresponding Kconfig symbol.

## Integration Points

This file is the build integration point for the MT8195 directory under `sound/soc/mediatek`. It connects source-level driver files to the kernel's ASoC configuration symbols and determines which translation units are linked together before platform probing can occur.

## Risks

Missing an object from `snd-soc-mt8195-afe-y` can produce link failures or a platform driver missing DAI/clock functionality. Adding an object to the wrong target can create circular or unresolved symbol dependencies. A machine driver built without the platform driver selected would not have the AFE component it expects at runtime.

## Test/Build Signals

Build with `CONFIG_SND_SOC_MT8195` to verify the composite AFE object links. Build with `CONFIG_SND_SOC_MT8195_MT6359` to verify the machine driver object links. A useful negative signal is any unresolved MT8195 AFE symbol or missing object reference during `sound/soc/mediatek/mt8195` compilation.
