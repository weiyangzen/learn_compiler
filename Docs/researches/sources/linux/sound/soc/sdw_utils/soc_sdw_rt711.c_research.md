# Research: sources/linux/sound/soc/sdw_utils/soc_sdw_rt711.c

## Purpose
This file handles non-SDCA Realtek RT711 SoundWire headset setup. It adds optional codec software-node properties before card registration, then initializes DAPM routes and jack reporting at runtime.

## Important APIs/Data Structures
- `rt711_add_codec_device_props()` creates a software node containing `realtek,jd-src` when the machine quirk supplies a jack-detect source.
- `rt711_map[]` maps RT711 headphone and mic pins.
- `rt711_jack_pins[]` defines headphone/mic jack pins.
- Exported helpers: `asoc_sdw_rt711_init()`, `asoc_sdw_rt711_exit()`, and `asoc_sdw_rt711_rtd_init()`.

## Control Flow
`asoc_sdw_rt711_init()` runs only on playback, finds the SoundWire device by codec name, adds software-node properties, and stores the device in `ctx->headset_codec_dev`. Runtime init appends `hs:rt711`, adds DAPM routes, creates a four-button `Headset Jack`, assigns key codes, and registers the jack. Exit removes the software node and releases the stored device.

## Dependencies
Depends on SoundWire bus lookup, ASoC DAPM/jack/control APIs, input key definitions, and shared quirk macros from SoundWire utilities. It is one of the codec-info init/rtd-init/exit callbacks in `soc_sdw_utils.c`.

## Integration Points
The property injection must happen before `snd_soc_register_card()` so the RT711 codec driver sees `realtek,jd-src` during probe. Cleanup is driven by `asoc_sdw_mc_dailink_exit_loop()` in `soc_sdw_utils.c`.

## Risks
Missing SoundWire device lookup returns `-EPROBE_DEFER`, so probe order matters. `asoc_sdw_rt711_exit()` removes the software node unconditionally when a device is stored, unlike the SDCA common helper that checks the quirk. Device reference ownership must stay paired with `put_device()`.

## Test/Build Signals
Runtime success includes no probe deferral loop, expected `realtek,jd-src` property when quirked, working headset jack/buttons, and clean software-node removal during card teardown.
