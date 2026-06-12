# Research: sources/linux/sound/isa/sb/emu8000_synth.c

## Purpose
`emu8000_synth.c` is the sequencer-driver plugin that binds `SNDRV_SEQ_DEV_ID_EMU8000` devices to the generic ALSA Emux synthesizer. It allocates Emux state, installs EMU8000 operators, creates sample memory management, registers the synth, optionally creates the EMU8000 PCM device, and cleans resources on removal.

## Important APIs/Data Structures
The file defines a `struct snd_seq_driver` named `emu8000_driver`, with `probe` and `remove` callbacks and `argsize = sizeof(struct snd_emu8000 *)`. `snd_emu8000_probe()` consumes the hardware pointer placed in the sequencer device argument by `snd_emu8000_new()`. It initializes `struct snd_emux` fields such as `hw`, `max_voices`, `num_ports`, `memhdr`, `midi_ports`, `midi_devidx`, `linear_panning`, and `hwdep_idx`.

## Control Flow
Probe validates the hardware pointer and rejects duplicate Emux setup, allocates an Emux instance, installs EMU8000 callbacks, allocates a util memory header sized to detected DRAM, registers Emux with the ALSA sequencer, optionally creates an `Emu8000 PCM` playback device if memory exists, and stores the hardware pointer in `dev->driver_data`. Remove frees the optional PCM device, Emux instance, and memory header, then clears pointers.

## Dependencies
It depends on `emu8000_local.h`, ALSA sequencer device registration, Emux APIs, util memory APIs, and the low-level hardware setup performed earlier by `emu8000.c`.

## Integration Points
`emu8000.c` creates the `SNDRV_SEQ_DEV_ID_EMU8000` device when a card asks for sequencer ports. This file registers the matching sequence driver with `module_snd_seq_driver()`. `emu8000_callback.c`, `emu8000_patch.c`, and `emu8000_pcm.c` provide the behavior installed or called during probe.

## Risks
Probe failure paths must free both Emux and memory header consistently. If `hw->memhdr` was unexpectedly non-null, the code frees it before replacing it. PCM creation is best-effort after Emux registration, so synth registration can succeed even if PCM setup later fails only through the called helper result being ignored.

## Test/Build Signals
Build signal is successful `snd-emu8000-synth` module compilation. Runtime signals include sequencer driver binding to `EMU-8000`, Emux ports appearing, SoundFont memory sized to detected DRAM, optional PCM creation, and clean removal without stale `hw->emu` or `hw->memhdr`.
