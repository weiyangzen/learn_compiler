# Research: sources/linux/sound/soc/codecs/rt712-sdca-dmic.c

## Purpose
This file implements the standalone RT712 SDCA DMIC SoundWire codec driver. It exposes a mic-array-only ASoC component with capture controls, DAPM routes, SoundWire stream setup, register maps, slave properties, probe/remove, and PM handling.

## Important APIs/data structures
The private state is `struct rt712_sdca_dmic_priv` from `rt712-sdca-dmic.h`, with normal and MBQ regmaps, component, SoundWire slave, bus params, init flags, and FU1E mute shadow state. Register access is governed by `rt712_sdca_dmic_regmap` and `rt712_sdca_dmic_mbq_regmap`; indexed helpers provide vendor register read/write/update access. `rt712_sdca_dmic_snd_controls`, DAPM widgets/routes, `rt712_sdca_dmic_dai`, and `rt712_sdca_dmic_ops` define the ALSA surface.

## Control flow
Probe creates MBQ and normal SoundWire regmaps and calls `rt712_sdca_dmic_init()`. Init allocates state, sets regcache-only mode, initializes default mutes, registers the component and single capture DAI, and enables runtime PM. On `SDW_SLAVE_ATTACHED`, `rt712_sdca_dmic_update_status()` calls `rt712_sdca_dmic_io_init()`, which performs hardware setup and cache transitions. PCM `hw_params` builds a TX stream config, maps capture to port 2, validates up to four channels and supported rates, adds the SoundWire slave, and writes SDCA mic-array sample frequency controls.

## Dependencies
The file depends on Linux regmap, SoundWire and SoundWire MBQ APIs, runtime PM, ASoC controls/DAPM/DAI helpers, SDCA macros, and the shared RT712 SDCA constants from `rt712-sdca.h` plus local defaults from `rt712-sdca-dmic.h`.

## Integration points
The SoundWire driver binds RT712-family DMIC IDs `0x1712`, `0x1713`, `0x1716`, and `0x1717`. The DAI `rt712-sdca-dmic-aif1` exposes `DP2 Capture` with one to four channels. DAPM routes connect DMIC inputs through ADC muxes and FU1E to DP2TX. Runtime PM suspend switches both regmaps to cache-only mode; resume waits for reinitialization when needed and syncs both caches.

## Risks
The driver has no interrupt callback, so it depends on the bus/status path and PM to keep state coherent. `rt712_sdca_dmic_hw_params()` adds the SoundWire slave before all parameter validation; later errors can require careful cleanup by caller paths. Four-channel FU1E mute state is mirrored in software, so control and DAPM event ordering can cause unexpected capture muting if shadow state diverges.

## Test/build signals
Build signals include valid inclusion of both RT712 SDCA headers and successful module registration. Runtime signals include SoundWire binding to DMIC part IDs, source port 2 property setup, component/DAI registration, successful capture at 16/32/44.1/48/96/192 kHz with S16/S20_3LE/S24 formats, DAPM power transitions for FU1E/PDE11, and clean PM cache sync after suspend/resume.
