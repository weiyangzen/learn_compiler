# Research: sources/linux/include/linux/platform_data/asoc-pxa.h

## Purpose
Defines PXA AC97/audio platform operations and reset configuration.

## Important APIs/Data Structures
`pxa2xx_audio_ops_t` contains startup, shutdown, suspend, resume, private data, AC97 reset GPIO, and codec platform-data array indexed by `AC97_BUS_MAX_DEVICES`. APIs include `pxa_set_ac97_info()` and `pxa27x_configure_ac97reset()`.

## Control Flow
Board code registers audio ops; the PXA audio driver calls lifecycle callbacks around PCM activity and power transitions. Reset GPIO configuration handles PXA27x AC97 reset-line quirks.

## Dependencies
Includes ALSA headers `sound/core.h`, `sound/pcm.h`, and `sound/ac97_codec.h`.

## Integration Points
Connects PXA ASoC/AC97 machine code, ALSA PCM substreams, codec platform data, and platform reset GPIO handling.

## Risks
A `reset_gpio` of `-1` means no GPIO reset, while omitted behavior may default to GPIO 113 on affected CPUs. Incorrect callback lifetimes can break PCM startup or suspend/resume.

## Test/Build Signals
Build PXA AC97 audio. Runtime tests should cover PCM open/close, suspend/resume, AC97 reset behavior, and codec device enumeration.
