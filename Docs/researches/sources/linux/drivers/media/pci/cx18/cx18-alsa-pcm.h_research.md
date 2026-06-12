# Research: sources/linux/drivers/media/pci/cx18/cx18-alsa-pcm.h

## Purpose
Declares cx18 ALSA PCM creation and the PCM-data announcement callback.

## Important APIs/Data Structures
Exports `int snd_cx18_pcm_create(struct snd_cx18_card *cxsc);` and `void cx18_alsa_announce_pcm_data(struct snd_cx18_card *card, u8 *pcm_data, size_t num_bytes);`.

## Control Flow
No runtime flow exists in the header. The callback declaration documents the path used by cx18 mailbox/stream code to deliver PCM data into ALSA.

## Dependencies
Assumes `struct snd_cx18_card`, `u8`, and `size_t` are declared by including files.

## Integration Points
Connects ALSA card setup in `cx18-alsa-main.c` and data delivery from the main cx18 driver to the PCM implementation.

## Risks
No include guard is present; current prototypes are safe to repeat, but the header should get a guard if expanded.

## Test/Build Signals
Compile/link of `cx18-alsa-main.o` and callers of `cx18_alsa_announce_pcm_data` validate the declarations.
