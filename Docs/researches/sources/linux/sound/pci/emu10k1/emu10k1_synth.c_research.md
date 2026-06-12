# Research: sources/linux/sound/pci/emu10k1/emu10k1_synth.c

## Purpose
This file registers the EMU10K1 wavetable synth as an ALSA sequencer driver. It probes sequencer devices created by the PCI driver, constructs an emux synth instance, wires EMU10K1 operations, and tears the synth down on removal.

## Important APIs/Data Structures
Important functions are `snd_emu10k1_synth_probe()` and `snd_emu10k1_synth_remove()`. Important data structures are `struct snd_seq_driver emu10k1_synth_driver`, `struct snd_emux`, `struct snd_emu10k1`, and `struct snd_emu10k1_synth_arg`.

## Control Flow
Probe reads the sequencer device argument, exits if no ports are requested, clamps `max_voices` to 1..64, allocates an emux instance, installs EMU10K1 callbacks with `snd_emu10k1_ops_setup()`, fills hardware, voice, port, memory, MIDI, panning, and hwdep fields, registers emux with ALSA, then stores `hw->synth` and `hw->get_synth_voice` under `voice_lock`. Remove clears those hardware back-pointers under the same lock and frees the emux instance.

## Dependencies
This file depends on `emu10k1_synth_local.h`, ALSA sequencer/emux APIs, and module registration through `module_snd_seq_driver()`. It is paired with `emu10k1.c`, which creates `SNDRV_SEQ_DEV_ID_EMU10K1_SYNTH` devices when sequencer support is enabled.

## Integration Points
The main PCI driver passes `hwptr`, card index, requested sequencer ports, and max voices through `struct snd_emu10k1_synth_arg`. `emu10k1_callback.c` and `emu10k1_patch.c` provide the operations installed into the emux instance.

## Risks
The synth driver silently does nothing when `seq_ports <= 0`, so users may see no synth despite successful driver load. Failure after `snd_emux_new()` must free emux. Back-pointer updates require `voice_lock` to coordinate with voice stealing in the main hardware driver.

## Test/Build Signals
Build with `CONFIG_SND_EMU10K1_SEQ`. Runtime signals include sequencer device probe, emux registration, requested port count and voice clamp behavior, SoundFont loading, MIDI synth playback, and clean removal.
