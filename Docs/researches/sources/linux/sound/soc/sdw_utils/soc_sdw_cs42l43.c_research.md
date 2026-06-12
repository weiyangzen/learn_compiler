# Research: sources/linux/sound/soc/sdw_utils/soc_sdw_cs42l43.c

## Purpose
This file provides SoundWire machine-driver helpers for CS42L43 headset, speaker, and DMIC paths, including jack creation, sysclk setup, speaker volume limiting, and optional CS35L56 sidecar amplifier accounting.

## Important APIs/Data Structures
Key route arrays are `cs42l43_hs_map`, `cs42l43_spk_map`, and `cs42l43_dmic_map`. `soc_jack_pins` maps headphone/lineout and headset mic pins. Exported helpers are `asoc_sdw_cs42l43_hs_rtd_init()`, `asoc_sdw_cs42l43_spk_rtd_init()`, `asoc_sdw_cs42l43_spk_init()`, and `asoc_sdw_cs42l43_dmic_rtd_init()`.

## Control Flow
Headset init appends `hs:cs42l43`, adds headphone/mic routes, creates a jack with mechanical, AV out, headset, lineout, and four buttons, maps keys, registers the jack with the codec, and sets CS42L43 sysclk to SoundWire. Speaker init limits "cs42l43 Speaker Digital Volume" to `CS42L43_SPK_VOLUME_0DB`, adds speaker routes, and sets sysclk. Speaker card init increments amp count only for playback links and delegates sidecar amp accounting. DMIC init appends a component tag and adds PDM-to-DMIC routes.

## Dependencies
The file depends on CS42L43 clock constants, ASoC DAPM/jack/card APIs, input key codes, SoundWire types, `soc_sdw_utils.h`, and the CS35L56 bridge helper.

## Integration Points
Generic SoundWire machine drivers use these helpers as link init callbacks and codec-info hooks. The headset jack is stored in `asoc_sdw_mc_private.sdw_headset`.

## Risks
The helpers assume conventional card endpoint names: "Headphone", "Headset Mic", "Speaker", and "DMIC". Speaker volume limit and route names are hard-coded for CS42L43 control/widget names. Headset and speaker init both program sysclk; ordering should be benign but should be tested.

## Test/Build Signals
Runtime signals are successful route additions, jack/button events, sysclk programming, speaker volume-limit log, DMIC route activation, and correct `amp_num` accounting with and without sidecar CS35L56 amps.
