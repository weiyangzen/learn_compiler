# Research: sources/linux/include/sound/ak4531_codec.h

## Purpose
This header defines the ALSA mixer-facing abstraction for the Asahi Kasei AK4531 codec. Although described as AC97-like, it supplies AK4531-specific register offsets, a small codec state object, mixer creation, and optional PM helpers.

## Important APIs/Data Structures
Register constants cover master, voice, FM, CD, line, AUX, mono, microphone, mono-out, output mixer switches, input mixer switches, reset/powerdown, clock select, AD input select, and microphone gain. `struct snd_ak4531` provides a hardware `write` callback, private data, private free callback, cached register array, and `reg_mutex`. `snd_ak4531_mixer()` creates mixer controls and can return the initialized codec object. PM builds expose `snd_ak4531_suspend()` and `snd_ak4531_resume()`; non-PM builds provide empty stubs.

## Control Flow
The low-level driver provides a write callback and private context, then calls `snd_ak4531_mixer()` to build ALSA controls and initialize the register cache. Mixer control callbacks write AK4531 registers through the callback while serializing cache updates with `reg_mutex`. PM paths save or restore codec state through the exported helpers.

## Dependencies
The header includes ALSA info and control headers. It uses `struct mutex`, `struct snd_card`, and ALSA control types through those dependencies and surrounding kernel includes.

## Integration Points
The AK4531 abstraction integrates with older ALSA card drivers that need a reusable mixer implementation for this codec. It bridges codec register programming to ALSA mixer controls without defining PCM transport.

## Risks
Only a write callback is present, so the cached `regs` array is the authoritative software view after initialization. If hardware state changes outside this helper, controls may become stale. The codec is AC97-like but not AC97, so using standard AC97 register constants would be wrong.

## Test/Build Signals
Build signals include PM and non-PM configurations. Runtime signals include mixer controls appearing, cached values matching writes, reset/clock/input-selection registers set as expected, and suspend/resume restoring audible mixer state.

