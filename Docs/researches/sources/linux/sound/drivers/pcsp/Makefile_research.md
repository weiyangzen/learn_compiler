# Research: sources/linux/sound/drivers/pcsp/Makefile

## Purpose
This Makefile defines the composite object for the ALSA PC speaker driver. It builds PCM playback, mixer, and input beep support into `snd-pcsp.o` when `CONFIG_SND_PCSP` is enabled.

## Important APIs/data structures
- `snd-pcsp-y` lists `pcsp.o`, `pcsp_lib.o`, `pcsp_mixer.o`, and `pcsp_input.o`.
- `obj-$(CONFIG_SND_PCSP)` selects the composite object.

## Control flow
Kbuild composes the listed objects into `snd-pcsp.o` and links it only when PC speaker ALSA support is configured.

## Dependencies
This file depends on Kbuild composite-object syntax and the `CONFIG_SND_PCSP` configuration symbol. It references `pcsp_mixer.o`, which is not in this work item but is part of the same driver build.

## Integration points
It ties the platform driver, PCM hrtimer engine, mixer controls, and input beeper bridge into one module.

## Risks
Any missing object from the composite list breaks the driver link. Since mixer code is built unconditionally into the composite, mixer symbol availability is required even when PCM is disabled at runtime through `nopcm`.

## Test/build signals
Build signals are successful creation of `snd-pcsp.o` under `CONFIG_SND_PCSP` and resolution of symbols across `pcsp.o`, `pcsp_lib.o`, `pcsp_mixer.o`, and `pcsp_input.o`.
