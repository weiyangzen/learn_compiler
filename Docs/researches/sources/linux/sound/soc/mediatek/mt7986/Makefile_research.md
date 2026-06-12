# Research: sources/linux/sound/soc/mediatek/mt7986/Makefile

## Purpose
This Makefile selects the MT7986 AFE platform and WM8960 machine driver objects for ASoC builds. It composes the platform module from the PCM core and eTDM DAI implementation.

## Important APIs/Data Structures
- `snd-soc-mt7986-afe-y` includes `mt7986-afe-pcm.o` and `mt7986-dai-etdm.o`.
- `obj-$(CONFIG_SND_SOC_MT7986)` builds `snd-soc-mt7986-afe.o`.
- `obj-$(CONFIG_SND_SOC_MT7986_WM8960)` builds `mt7986-wm8960.o`.

## Control Flow
Kbuild links PCM and eTDM code into the MT7986 platform object when the platform config is enabled. The WM8960 machine driver is built independently under its own config.

## Dependencies
The platform object requires common MediaTek AFE helpers and the eTDM DAI registration function. The machine driver requires the MT7986 platform DAIs and the WM8960 codec driver.

## Integration Points
The file ensures `mt7986_dai_etdm_register()` is available to `mt7986-afe-pcm.c`. The machine card links user-facing DL/UL memif streams to the platform eTDM backend.

## Risks
- Omitting `mt7986-dai-etdm.o` would leave only memif DAIs and break the WM8960 backend path.
- Source errors in either platform object break `CONFIG_SND_SOC_MT7986` entirely.

## Test/Build Signals
Build with both MT7986 config symbols enabled. Expected artifacts are `snd-soc-mt7986-afe.o` and `mt7986-wm8960.o`, with an `ETDM` DAI present at runtime.
