# Research: sources/linux/sound/usb/hiface/chip.h

## Purpose
`chip.h` defines the private device object shared between the hiFace probe layer and PCM layer.

## Important APIs/data structures
`struct hiface_chip` contains `struct usb_device *dev`, `struct snd_card *card`, and `struct pcm_runtime *pcm`. It forward-declares `struct pcm_runtime`.

## Control flow
No executable flow exists. Probe fills `dev` and `card`; PCM initialization fills `pcm`; disconnect and abort consume those fields.

## Dependencies
The header includes Linux USB and ALSA core declarations.

## Integration points
`chip.c` allocates this structure as ALSA card private data. `pcm.c` stores runtime state through `chip->pcm` and uses `chip->dev` for USB URBs/control messages.

## Risks
The structure is small and lifetime-bound to `snd_card`; users must not access `chip->pcm` after PCM free or disconnect abort without checking.

## Test/build signals
Compile-time use confirms consistency between `chip.c` and `pcm.c`. Runtime issues would appear as null `chip->pcm` in abort paths or stale USB device use after disconnect.
