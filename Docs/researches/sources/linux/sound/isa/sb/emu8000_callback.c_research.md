# Research: sources/linux/sound/isa/sb/emu8000_callback.c

## Purpose
`emu8000_callback.c` connects the EMU8000 hardware to the generic ALSA Emux synthesizer engine. It supplies voice allocation, prepare/trigger/release/update/reset callbacks, SoundFont sample callbacks, effect-load handling, SysEx handling, and optional OSS sequencer ioctl handling.

## Important APIs/Data Structures
The main integration object is `emu8000_ops`, a `struct snd_emux_operators` installed by exported `snd_emu8000_ops_setup()`. It references `snd_emu8000_sample_new()`, `snd_emu8000_sample_free()`, `snd_emu8000_sample_reset()`, and local callbacks such as `get_voice()`, `start_voice()`, `trigger_voice()`, `release_voice()`, `terminate_voice()`, `update_voice()`, `reset_voice()`, `load_fx()`, and `sysex()`.

## Control Flow
When Emux needs a voice, `get_voice()` scans available voices by state and age, preferring off, released, then playing voices. `start_voice()` programs an EMU8000 channel with sample addresses, pitch, envelope, filter, pan, chorus, and current address values. `trigger_voice()` starts the volume envelope and writes reverb/pitch target. Release and terminate write envelope shutdown values. `update_voice()` selectively updates pitch, volume, pan, modulation, tremolo, LFO2, and filter Q. SysEx and OSS ioctl handlers update chorus, reverb, and equalizer settings through low-level EMU8000 helpers.

## Dependencies
The file depends on `emu8000_local.h`, ALSA Emux data structures, MIDI controller definitions, optional OSS sequencer support, and low-level EMU8000 register macros/functions. It expects `struct snd_emu8000` to have an initialized `emu` field before `snd_emu8000_ops_setup()` is called.

## Integration Points
`emu8000_synth.c` calls `snd_emu8000_ops_setup()` during sequencer-device probe. The callbacks are then invoked by generic Emux and SoundFont code for MIDI playback, patch loading, and effect uploads. `load_fx()` strips a 16-byte patch header before routing custom effect payloads to `snd_emu8000_load_chorus_fx()` or `snd_emu8000_load_reverb_fx()`.

## Risks
Voice stealing is deliberate when no free voice exists and can terminate audible playback. Register programming uses many packed fields and depends on SoundFont-normalized values already being valid. The `load_fx()` pointer arithmetic assumes the incoming payload includes at least the skipped header. Real-time updates depend on `vp->port->ctrls[EMUX_MD_REALTIME_PAN]` for pan changes.

## Test/Build Signals
Build signals include successful linkage into `snd-emu8000-synth`. Runtime signals include Emux registration, MIDI notes allocating and triggering voices, SoundFont sample callbacks being invoked, SysEx chorus/reverb changes taking effect, and optional OSS ioctl compatibility when configured.
