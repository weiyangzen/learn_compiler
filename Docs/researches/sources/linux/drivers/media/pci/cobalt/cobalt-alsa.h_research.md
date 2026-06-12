# Research: sources/linux/drivers/media/pci/cobalt/cobalt-alsa.h

## Purpose
Defines the private ALSA state for Cobalt streams and declares ALSA lifecycle hooks used by the V4L2 node registration code.

## Important APIs/Data Structures
`struct snd_cobalt_card` stores the owning `cobalt_stream`, ALSA `snd_card`, capture ring counters, playback ring counters, capture/playback substream pointers, and reference counters for active capture/playback users. It declares `cobalt_alsa_init` and `cobalt_alsa_exit`.

## Control Flow
No executable flow is present. The state fields are mutated by `cobalt-alsa-main.c` during card creation/destruction and by `cobalt-alsa-pcm.c` during PCM open, close, prepare, trigger, pointer, and VB2-thread callbacks.

## Dependencies
Depends on ALSA core types and `struct cobalt_stream`; only `struct snd_card` is forward-declared, so including C files must provide the other declarations.

## Integration Points
The `struct cobalt_stream::alsa` pointer in `cobalt-driver.h` points to this object. It links Cobalt V4L2 stream registration to ALSA card and PCM operations.

## Risks
The state mixes capture and playback fields in one struct, so changes must preserve which fields are valid for input and output streams. Counter updates happen from ALSA callbacks and VB2 threads, making lock discipline important.

## Test/Build Signals
Build should validate that all users include the necessary ALSA and Cobalt definitions. Runtime signals include correct card naming, capture/playback pointer progression, and clean teardown through `cobalt_alsa_exit`.
