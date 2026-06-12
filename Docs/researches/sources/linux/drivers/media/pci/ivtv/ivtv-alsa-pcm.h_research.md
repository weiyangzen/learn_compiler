# Research: sources/linux/drivers/media/pci/ivtv/ivtv-alsa-pcm.h

## Purpose
This header declares the PCM creation function for the ivtv ALSA module.

## Important APIs/Data Structures
It exposes `int snd_ivtv_pcm_create(struct snd_ivtv_card *itvsc);`. The `struct snd_ivtv_card` definition lives in `ivtv-alsa.h`.

## Control Flow
`ivtv-alsa-main.c` calls `snd_ivtv_pcm_create()` after creating and naming the ALSA card. The implementation allocates and configures the capture-only PCM device.

## Dependencies
The header relies on callers including or otherwise knowing `struct snd_ivtv_card`. It is part of the `ivtv-alsa.o` two-object module contract.

## Integration Points
This is the compile-time boundary between module setup and PCM operation implementation.

## Risks
The header intentionally exposes only one function; future PCM controls or callbacks would need explicit declarations here. Include order matters if a C file has not seen `struct snd_ivtv_card`.

## Test/Build Signals
Build signals include successful resolution of `snd_ivtv_pcm_create()` when linking `ivtv-alsa-main.o` with `ivtv-alsa-pcm.o`.
