# Research: sources/linux/drivers/media/pci/cobalt/cobalt-alsa-pcm.h

## Purpose
Declares the PCM creation API used by the Cobalt ALSA card setup code.

## Important APIs/Data Structures
Exports `int snd_cobalt_pcm_create(struct snd_cobalt_card *cobsc);`. The `struct snd_cobalt_card` type is declared in `cobalt-alsa.h`.

## Control Flow
No runtime flow exists in this header. It enables `cobalt-alsa-main.c` to call the PCM implementation.

## Dependencies
Depends on the declaration of `struct snd_cobalt_card` from the including context. It does not include headers itself, so include order matters.

## Integration Points
Connects the ALSA card layer to `cobalt-alsa-pcm.c`, which creates capture or playback PCM devices depending on stream direction.

## Risks
The header has no include guard. Multiple inclusion is harmless for this single prototype, but adding definitions later would need a guard.

## Test/Build Signals
Compilation of `cobalt-alsa-main.c` with this prototype and successful link with `cobalt-alsa-pcm.o` are the primary signals.
