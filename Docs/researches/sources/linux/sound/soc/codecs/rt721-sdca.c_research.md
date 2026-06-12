# Research: sources/linux/sound/soc/codecs/rt721-sdca.c

## Purpose
This file implements the RT721 SDCA ASoC codec core. It handles headphone/speaker playback, headset and DMIC capture, SDCA mixer controls, ADC mux routing, DAPM power events, combo-jack and HID button reporting, hardware presets, SoundWire DAI operations, and delayed hardware initialization.

## Important APIs/Data Structures
The exported functions are `rt721_sdca_init()` and `rt721_sdca_io_init()`. `struct rt721_sdca_priv` stores two regmaps, delayed works, jack state, calibration and interrupt locks, DAPM/mixer mute shadow state, and initialization flags.

Important callbacks include `rt721_sdca_jack_detect_handler()`, `rt721_sdca_btn_check_handler()`, preset routines for DMIC/amp/jack blocks, jack registration via `rt721_sdca_set_jack_detect()`, generic gain callbacks, FU0F/FU1E capture mute synchronization, DMIC gain callbacks, ADC mux get/put callbacks, DAPM event handlers for FUs/PDEs, and `rt721_sdca_pcm_hw_params()`. The component driver is `soc_sdca_dev_rt721`.

## Control Flow
`rt721_sdca_init()` allocates state, stores regmaps, enables cache-only mode, initializes locks and delayed work, sets DAPM/mixer mutes to true, and registers the component with three DAIs. Hardware setup is deferred to `rt721_sdca_io_init()`, which enables regmap I/O, sets up runtime PM on first attach, temporarily bypasses caches on reinit, runs DMIC/amp/jack preset sequences, marks caches dirty after reinit, and sets `hw_init`.

PCM setup maps AIF1 playback/capture to ports 1/2, AIF2 playback to port 3, and AIF3 DMIC capture to port 6. It adds the SoundWire slave to the stream, validates channels, maps rates to SDCA sample-frequency indexes, and writes the index to the function clock selector for the active DAI. Jack interrupt work reads headset mode and HID button packets, reports `SND_JACK_HEADSET` and buttons, and reschedules button polling until release.

## Dependencies
The file depends on ASoC controls/DAPM, ALSA jack reporting, PCM helpers, SoundWire stream helpers and registers, regmap, runtime PM, bit operations, delays, `rt721-sdca.h`, and shared RT SDCA helpers from `rt-sdw-common.h`.

## Integration Points
It integrates with `rt721-sdca-sdw.c`, which provides regmaps, SoundWire status changes, and SDCA interrupt scheduling. Machine drivers consume DAIs `rt721-sdca-aif1`, `rt721-sdca-aif2`, and `rt721-sdca-aif3`, and call the component jack-detect hook. DAPM routes connect HP, speaker, headset mic, line/mic inputs, and DMIC paths to SoundWire ports.

## Risks
Large vendor preset sequences are hardware-revision sensitive and mostly unchecked beyond regmap return paths. Jack and button detection depends on delayed work ordering and SDCA interrupt state preserved by the bus wrapper. DAPM mute state is mirrored in software booleans; inconsistent updates can leave FU0F/FU1E muted despite mixer changes. `hw_params` supports a wider rate switch than the advertised `RT721_STEREO_RATES` macro, so machine constraints and code capability can diverge.

## Test/Build Signals
Build requires ASoC, SoundWire, regmap, jack, and runtime PM support. Runtime tests should cover all three DAIs and their ports, playback and capture sample-rate programming, DAPM power events, mixer get/put for headphone/speaker/mic/DMIC controls, ADC mux routing, jack insertion/removal, button press/release reports, attach reinitialization, and suspend/resume with active jack detection.
