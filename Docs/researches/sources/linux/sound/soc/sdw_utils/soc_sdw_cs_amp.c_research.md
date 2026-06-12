# Research: sources/linux/sound/soc/sdw_utils/soc_sdw_cs_amp.c

## Purpose
This file contains generic SoundWire machine helpers for Cirrus CS35L56 amplifier playback and feedback-capture links. It limits speaker volume, adds speaker DAPM routes, and configures feedback TDM slots across aggregated amps.

## Important APIs/Data Structures
- `CS_AMP_CHANNELS_PER_AMP` defines four feedback TX channels per amp.
- `CS35L56_SPK_VOLUME_0DB` caps the speaker volume control at the 0 dB maximum.
- `asoc_sdw_cs35l56_volume_limit()` builds `<prefix> Speaker Volume` and calls `snd_soc_limit_volume()`.
- `asoc_sdw_cs_spk_rtd_init()` adds playback routes from codec SPK widgets to the generic `Speaker`.
- `asoc_sdw_cs_spk_feedback_rtd_init()` distributes capture TDM slots.
- `asoc_sdw_cs_amp_init()` increments `info->amp_num` for playback links.

## Control Flow
Playback runtime init iterates runtime codec DAIs, filters names containing `cs35l56`, derives `<prefix> SPK`, applies the volume limit, and adds one route to `Speaker`.

Feedback init computes amps per bus from `num_codecs / num_cpus`, rejects zero or more than four amps per bus, divides four channels across amps, then walks channel maps and calls `snd_soc_dai_set_tdm_slot()` with an incrementing channel mask per CPU.

## Dependencies
Depends on ASoC card, ACPI, DAI, DAPM, and SoundWire utility declarations. `soc_sdw_utils.c` selects these callbacks for CS35L56 SoundWire amplifier endpoints.

## Integration Points
The file complements generic `soc_sdw_utils.c` DAI-link parsing and `asoc_sdw_hw_params()` channel-mask handling. Its route and volume-control names must align with the DAPM widgets and controls registered by the codec/card setup.

## Risks
The feedback path assumes a clean codec/CPU ratio and four feedback slots. Channel map CPU indices must fit the local `ch_slot[8]` array; the code warns if CPU count exceeds it but still relies on valid maps. String-size limits for widget names are fixed at 16 bytes.

## Test/Build Signals
Build requires the exported helpers to match declarations in `soc_sdw_utils.h`. Runtime signals include no volume-limit failures, valid DAPM route insertion, and successful `snd_soc_dai_set_tdm_slot()` calls for feedback links.
