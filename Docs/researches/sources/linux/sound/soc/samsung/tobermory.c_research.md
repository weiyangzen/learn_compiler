# Research: sources/linux/sound/soc/samsung/tobermory.c

## Purpose
This file is the ASoC machine driver for the Tobermory audio board using a Samsung I2S controller and WM8962 codec. It registers a single CPU-to-codec link, defines simple DAPM routing for headphones, headset mic, analog mic, digital mic, and speaker, and handles WM8962 FLL/SYSCLK transitions.

## Important APIs/Data Structures
The driver centers on `tobermory_dai[]` and the `tobermory` `struct snd_soc_card`. It uses `tobermory_ops.hw_params` to remember the active PCM sample rate in the file-static `sample_rate`, and card bias callbacks use that rate to program the WM8962 FLL. `tobermory_headset` and `tobermory_headset_pins[]` define headset reporting.

## Control Flow
`tobermory_probe()` assigns the card device and registers the card. `tobermory_late_probe()` sets the codec to 32.768 kHz MCLK, creates the headset jack, and calls `wm8962_mic_detect()` to enable codec jack detection. On DAPM transition from standby to prepare, `tobermory_set_bias_level()` starts the WM8962 FLL from the 32.768 kHz MCLK to `sample_rate * 512`; on return to standby, `tobermory_set_bias_level_post()` switches back to MCLK and stops the FLL.

## Dependencies
The driver depends on ASoC card/DAPM/jack APIs, platform-driver registration, Samsung I2S device naming, and the WM8962 codec header/API. It assumes fixed device names `samsung-i2s.0` and `wm8962.1-001a`.

## Integration Points
The platform driver and module alias are both `tobermory`. The DAI format is I2S, normal bit/frame polarity, and codec bit/frame provider. `fully_routed = true` makes the listed DAPM routes authoritative for endpoint connectivity.

## Risks
`sample_rate` is a single global value updated by `hw_params`; unusual concurrent streams or startup before `hw_params` will use the default 44.1 kHz. The headset jack pin table maps both "Headset Mic" and "Headphone" to `SND_JACK_MICROPHONE`, which is unusual and should be treated carefully if jack reporting is changed. Fixed link index and legacy device names make the driver sensitive to board-file changes.

## Test/Build Signals
Compile with WM8962 and Samsung ASoC support enabled. Runtime health is indicated by successful card registration, initial WM8962 sysclk setup, jack creation, WM8962 mic-detect operation, and FLL start/stop logs remaining quiet across playback and suspend/resume.
