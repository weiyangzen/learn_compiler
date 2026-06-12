# Research: sources/linux/sound/pci/oxygen/xonar_cs43xx.c

## Purpose
This file implements Asus Xonar D1/DX models using CS4398 front DAC, CS4362A multichannel DAC, CS5361 ADC, CM9780 AC'97 routing, and optional external power detection.

## Important APIs/Data Structures
`struct xonar_cs43xx` embeds `struct xonar_generic` and shadows CS4398/CS4362A registers. Important helpers include cached I2C writes, `cs43xx_registers_init()`, D1/DX init/cleanup/suspend/resume, `set_cs43xx_params()`, DAC volume/mute/upmix callbacks, front-panel and rolloff mixer controls, AC'97 line/mic route callback, and `model_xonar_d1`.

## Control Flow
Model selection happens in `get_xonar_cs43xx_model()` based on subsystem ID. Init prepares I2C speed, seeds codec shadow registers, powers codecs down/up around configuration, configures GPIOs, initializes CS53x1 mode pins, and enables output after anti-pop delay. PCM rate changes update CS4398/CS4362A functional modes. Mixer changes update GPIO or codec registers.

## Dependencies
The file depends on `xonar.h`, `cm9780.h`, `cs4398.h`, `cs4362a.h`, ALSA control/PCM APIs, and Oxygen I2C/GPIO/AC'97 helpers.

## Integration Points
It integrates with `virtuoso.c` model dispatch and common Oxygen callbacks for DAC params, ADC params, volume/mute, center/LFE mix, AC'97 switch side effects, and register dumps.

## Risks
External-power handling changes interrupt masks through shared Xonar helpers. CS4362A channel register spacing is non-linear, making volume loops easy to break. AC'97 line/mic route side effects must stay synchronized with common mixer controls.

## Test/Build Signals
Build signals include successful linking into `snd-virtuoso`. Runtime signals include Xonar D1/DX detection, powered output after delay, working front-panel switch, rolloff control, channel volume/mute, and correct capture input routing.
