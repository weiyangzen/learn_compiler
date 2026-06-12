# Research: sources/linux/sound/soc/codecs/rt711-sdca.c

## Purpose
This file implements the ASoC component side of the RT711 SDCA SoundWire codec driver. It handles SDCA register access helpers, headset and button detection, ALSA mixer controls, DAPM routing and power events, DAI stream setup, component registration, and codec initialization once the SoundWire slave is attached.

## Important APIs/data structures
The driver state is `struct rt711_sdca_priv` from `rt711-sdca.h`, including the normal and MBQ regmaps, `sdw_slave`, cached bus params, jack work items, calibration and IRQ mutexes, jack state, hardware version, and mixer mute shadow state for FU0F/FU1E. The main exported entry points are `rt711_sdca_init()` and `rt711_sdca_io_init()`. Internal helpers include `rt711_sdca_index_read/write/update_bits()` for vendor indexed registers, `rt711_sdca_calibration()`, `rt711_sdca_headset_detect()`, `rt711_sdca_button_detect()`, and DAI callbacks in `rt711_sdca_ops`.

## Control flow
`rt711_sdca_init()` allocates private data, enables regcache-only mode for both regmaps, initializes delayed work and locks, sets default mute and jack-detect state, registers the component and DAIs, and enables runtime PM. Hardware programming is deferred until `rt711_sdca_io_init()` is called by the SoundWire bus glue after attachment. `rt711_sdca_io_init()` disables cache-only mode, optionally bypasses cache on reinit, resets the codec, reads the hardware version, applies VD0 or VD1 initialization, programs data-path and button interrupt details, runs calibration, enables HP output, initializes jack handling if a jack was already registered, marks hardware initialized, and releases runtime PM.

## Dependencies
This file depends on Linux regmap, SoundWire, runtime PM, ASoC component/DAI/DAPM, jack reporting, delayed workqueues, and SDCA helpers/macros. It includes `rt711-sdca.h` for state, register constants, SDCA entity IDs, channel IDs, rate indices, and public prototypes. It expects the SoundWire glue file to provide `regmap` and `mbq_regmap` instances and call its init and I/O init APIs.

## Integration points
The component driver `soc_sdca_dev_rt711` exposes ALSA controls, DAPM widgets/routes, and `.set_jack`. The DAI list exposes two RT711 SDCA interfaces: playback/capture on AIF1 and capture on AIF2, mapped to SoundWire ports DP3, DP2, and DP4 in `rt711_sdca_pcm_hw_params()`. Jack integration uses `snd_soc_jack_report()` through delayed work scheduled by SDCA interrupt handling in the SoundWire transport file. Runtime PM state is coordinated with regcache transitions.

## Risks
Jack and button detection is timing-sensitive and depends on SDCA interrupt flags, HID ownership handoff, and delayed work ordering. Calibration and power-state changes are protected by `calibrate_mutex`, but register sequences are hardware-specific and version-dependent. `rt711_sdca_pcm_hw_params()` adds the SoundWire slave before validating channel count and rate fully, so error paths after `sdw_stream_add_slave()` require care. Mute state is split between DAPM and mixer shadow booleans; regressions can leave paths unexpectedly muted or powered.

## Test/build signals
Build coverage should include this file with SoundWire, ASoC, and SDCA enabled. Useful runtime signals are successful component registration, `hw_init complete` debug messages, no calibration failure logs, successful `sdw_stream_add_slave()` for supported rates 44.1/48/96/192 kHz, jack insert/remove reports, button events, and clean suspend/resume without lost SDCA interrupts.
