# Research: sources/linux/sound/pci/mixart/mixart_mixer.h

## Purpose
This header declares the mixer-facing functions shared with the rest of the miXart driver. It keeps mixer implementation details private to `mixart_mixer.c` while exposing the operations needed by PCM setup and firmware initialization.

## Important APIs and Data Structures
The exported functions are `mixart_update_playback_stream_level(struct snd_mixart *chip, int is_aes, int idx)`, `mixart_update_capture_stream_level(struct snd_mixart *chip, int is_aes)`, and `snd_mixart_create_mixer(struct mixart_mgr *mgr)`. The argument types tie the mixer to per-card `snd_mixart` state and the shared `mixart_mgr`.

## Control Flow
The header has no executable flow. It declares the calls used when firmware setup creates ALSA controls and when PCM `hw_params` reapplies cached stream levels before programming a stream format.

## Dependencies
The header relies on forward-visible definitions of `struct snd_mixart` and `struct mixart_mgr`, normally supplied by including `mixart.h` before or alongside this header.

## Integration Points
`mixart_hwdep.c` calls `snd_mixart_create_mixer()` after firmware and connector initialization. `mixart.c` calls the stream-level update functions from its PCM hardware-parameter path. `mixart_mixer.c` provides the definitions.

## Risks
Because only prototypes are declared here, signature drift between the header and implementation would be caught at build time. The broader risk is call ordering: the functions assume firmware has enumerated pipe connector and physical I/O UIDs and that the manager mixer mutex is initialized by mixer creation.

## Test and Build Signals
Build signals are successful compilation of files including this header and successful linking to `mixart_mixer.o`. Runtime signals are mixer creation during firmware setup and stream-level updates during PCM configuration.
