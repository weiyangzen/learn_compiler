# Research: sources/linux/sound/soc/sdw_utils/soc_sdw_rt_sdca_jack_common.c

## Purpose
This file provides common headset jack support for Realtek SDCA SoundWire codecs RT711, RT712, RT713, RT721, and RT722. It handles optional jack-detect software properties, DAPM route selection, jack creation, button key mapping, and cleanup.

## Important APIs/Data Structures
- `rt_sdca_jack_add_codec_device_props()` adds `realtek,jd-src` from machine quirks.
- `rt711_sdca_map[]` through `rt722_sdca_map[]` define codec-specific headphone/mic routes.
- `rt_sdca_jack_pins[]` maps generic `Headphone` and `Headset Mic` pins.
- `need_sdca_suffix[]` preserves UCM compatibility for RT711 and RT713.
- Exported helpers: `asoc_sdw_rt_sdca_jack_init()`, `asoc_sdw_rt_sdca_jack_exit()`, and `asoc_sdw_rt_sdca_jack_rtd_init()`.

## Control Flow
Init finds the SoundWire device by codec name, adds optional software-node properties, and stores the device in card private data, skipping if already initialized. Runtime init appends `hs:<prefix>`, adds `-sdca` when required, selects a DAPM route table by name-prefix substring, creates a four-button `Headset Jack`, maps buttons to input keys, and registers the jack with the component. Exit removes the software node only when a jack-detect-source quirk was set.

## Dependencies
Depends on SoundWire bus lookup, ASoC DAPM/jack APIs, input key constants, and `SOC_SDW_JACK_JDSRC` quirk macros. It is referenced by multiple SDCA entries in `soc_sdw_utils.c`.

## Integration Points
The software-node path must run before codec component probe observes properties. Runtime route/jack setup uses `soc-card.c` and `soc-component.c`. Cleanup is called by the generic SoundWire DAI-link exit loop.

## Risks
Substring-based codec selection can misroute if prefixes are ambiguous. Exit returns early without `put_device()` when no jack-detect quirk is set even if `headset_codec_dev` is stored. The `-sdca` suffix is user-space ABI sensitive.

## Test/Build Signals
Runtime signals include correct card component suffixes, expected `realtek,jd-src` property on quirked systems, working jack/buttons, and no unsupported-prefix or route-add errors.
