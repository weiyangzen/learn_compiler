# Research: sources/linux/include/sound/opl3.h

## Purpose
This header defines Yamaha OPL2/OPL3/OPL4 FM-synthesis register constants, instrument patch structures, voice allocation state, device state, and driver APIs for ALSA hwdep and sequencer integration.

## Important APIs/Data Structures
Register macros cover global timers, OPL3/OPL4 mode, percussion, operator parameters, voice frequency/key-on, feedback/connection, stereo routing, and hardware variants. `struct fm_operator`, `struct fm_instrument`, and `struct fm_patch` represent FM patches. `struct snd_opl3_voice` tracks per-voice state, allocation time, note, key-on register, and MIDI channel. `struct snd_opl3` stores ports/resources, command callback, timers, hwdep, card, mode/rhythm/max voices, optional sequencer state, patch hash table, voice array, and locks. APIs include creation/init, timer and hwdep registration, open/ioctl/release, reset, patch load/find/clear, and interrupt handling.

## Control Flow
A driver creates an OPL3 instance with ports and hardware type, initializes registers, creates timers and hwdep access, and optionally exposes sequencer synthesis. Sequencer paths load patches, allocate voices, program operator/voice registers, schedule note-off handling, and reset or clear patches during teardown.

## Dependencies
The header includes ALSA core, hwdep, timer, sequencer MIDI emulation, OSS sequencer compatibility, seq device, and FM UAPI definitions. Sequencer fields and APIs are gated by `CONFIG_SND_SEQUENCER` and OSS sequencer support.

## Integration Points
Legacy FM-capable sound-card drivers include this header to expose hardware FM synthesis through ALSA hwdep and sequencer interfaces. `opl4.h` builds on this header for OPL4 creation.

## Risks
Hardware register programming is timing- and mode-sensitive, especially 2-operator versus 4-operator voices and left/right register banks. Voice allocation requires locking and note-off scheduling. Patch-table lifetime must match sequencer clients. Optional sequencer stubs alter behavior by config.

## Test/Build Signals
Build signals include OPL3 users with sequencer enabled and disabled. Runtime signals include hwdep open/ioctl/reset, timer interrupts, patch load/playback, MIDI note allocation, percussion mode, and clean release of patches and resources.
