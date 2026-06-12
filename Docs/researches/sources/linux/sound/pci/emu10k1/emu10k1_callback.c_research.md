# Research: sources/linux/sound/pci/emu10k1/emu10k1_callback.c

## Purpose
This file implements the hardware callback operations used by the EMU10K1 wavetable synth engine. It maps ALSA emux voice lifecycle events to EMU10K1 voice allocation, register programming, release, termination, modulation updates, and pitch-shift behavior.

## Important APIs/Data Structures
Important data structures are the voice-state enum, `struct best_voice`, and `emu10k1_ops`. Important functions include `snd_emu10k1_ops_setup()`, `snd_emu10k1_synth_get_voice()`, `lookup_voices()`, `get_voice()`, `start_voice()`, `trigger_voice()`, `release_voice()`, `update_voice()`, `terminate_voice()`, `free_voice()`, `make_fmmod()`, `make_fm2frq2()`, and `get_pitch_shift()`.

## Control Flow
`snd_emu10k1_ops_setup()` installs the callback table into `struct snd_emux`. Voice allocation scans existing emux voices by priority: free, off, released, playing, and ended states. `start_voice()` maps synth sample memory, adjusts sample offsets, programs routing, envelope, LFO, loop, cache, and filter registers. `trigger_voice()` starts pitch and volume envelope playback. Update/release/terminate callbacks write specific EMU10K1 registers as emux state changes.

## Dependencies
This file depends on `emu10k1_synth_local.h`, `<sound/asoundef.h>`, EMU10K1 register definitions and helper writes from `<sound/emu10k1.h>`, synth memory helpers, and ALSA emux structures. It assumes callers hold `voice_lock` for specific voice lookup paths as documented in comments.

## Integration Points
`emu10k1_synth.c` calls `snd_emu10k1_ops_setup()` during sequencer synth probe. `emu10k1_patch.c` supplies sample allocation/free callbacks referenced in `emu10k1_ops`. The main driver can call `snd_emu10k1_synth_get_voice()` through `hw->get_synth_voice` when PCM needs to steal a synth voice.

## Risks
Voice stealing and memory mapping are sensitive to lock ordering and reference counters such as `map_locked`. Several register values combine pitch, address, routing, and envelope fields, so bitfield mistakes can produce stuck or silent voices. `free_voice()` handles a known case where `hw` can be null, indicating fragile lifecycle behavior around plug/unplug.

## Test/Build Signals
Build with `CONFIG_SND_EMU10K1_SEQ`. Runtime signals include SoundFont playback, voice stealing under load, pitch/modulation/pan updates, release/terminate behavior, and no leaked mapped sample blocks.
