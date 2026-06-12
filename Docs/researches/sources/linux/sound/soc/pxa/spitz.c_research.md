# Research: sources/linux/sound/soc/pxa/spitz.c

## Purpose
This file implements the Sharp Zaurus SL-Cxx00 Spitz/Borzoi/Akita ASoC machine driver. It connects the PXA2xx I2S CPU DAI to a WM8750 codec, manages jack/speaker routing controls, drives GPIO mute and mic-bias lines, and sets codec clock rates by sample family.

## Important APIs/data structures
Static state tracks selected jack function, speaker function, and GPIO descriptors. `spitz_ext_control()` applies DAPM pin state and headphone mute GPIOs. `spitz_hw_params()` selects 12.288 MHz for 8/16/48/96 kHz and 11.2896 MHz for 11.025/22.05/44.1 kHz, then configures WM8750 and PXA2xx I2S sysclk. The card defines one `wm8750` DAI link and custom controls for jack/speaker function.

## Control flow
Probe acquires `mic`, `mute-l`, and `mute-r` GPIOs, assigns the card device, and registers the card. Stream startup calls `spitz_ext_control()` to sync DAPM with current user controls. Control setters update static state and re-run DAPM routing. The mic-bias DAPM event drives the mic GPIO with sleep-capable access.

## Dependencies
Dependencies include GPIO descriptors, ASoC card/DAPM/control APIs, WM8750 codec definitions, PXA2xx I2S constants, and the legacy PXA platform environment.

## Integration points
The platform-driver name is `spitz-audio`. The DAI link references CPU `pxa2xx-i2s`, codec `wm8750.0-001b`/`wm8750-hifi`, and platform `pxa-pcm-audio`.

## Risks
Codec and platform component names are hard-coded for legacy board setup. Static global state makes multiple card instances inappropriate. GPIO polarity must match board wiring for mute and mic bias. Unsupported sample rates leave `clk` at zero before codec sysclk setup.

## Test/build signals
Build requires `SND_PXA2XX_SOC_SPITZ`, WM8750, PXA2xx I2S, and GPIO support. Runtime validation should cover each jack function, speaker switch, GPIO mute behavior, mic bias event, and playback/capture at supported rate families.
