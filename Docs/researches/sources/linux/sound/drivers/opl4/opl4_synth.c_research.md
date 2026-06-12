# Research: sources/linux/sound/drivers/opl4/opl4_synth.c

## Purpose
This file renders MIDI events to the OPL4 PCM wavetable engine. It allocates hardware voices, selects YRW801 sound regions, computes pitch/volume/pan/vibrato, programs OPL4 per-voice registers, and handles note-off, termination, controllers, and master-volume sysex.

## Important APIs/data structures
- `snd_opl4_synth_reset()` initializes all 24 voices and on/off lists.
- `snd_opl4_synth_shutdown()` keys off all voices.
- `snd_opl4_note_on()`, `snd_opl4_note_off()`, `snd_opl4_terminate_note()`, `snd_opl4_control()`, and `snd_opl4_sysex()` implement sequencer MIDI behavior.
- `snd_opl4_pitch_map[]` maps cents within an octave to OPL4 F-number values.
- `snd_opl4_volume_table[]` maps MIDI volume values to attenuation units.
- `struct opl4_voice` caches the selected sound and register values for each hardware voice.

## Control flow
Synth reset damps all voices, clears the MIDI channel set, and puts every voice on the off list. Note-on chooses program 0 to 127 or the drum region table, finds up to two matching key regions, allocates oldest off voices or steals oldest on voices, stores channel/note/velocity/sound, writes tone number to trigger header loading, programs pan, pitch, and direct volume, waits for wave-header loading, writes envelope/LFO/tremolo parameters, then keys voices on. Note-off and terminate iterate matching voices and either key off or damp them. Controller handling updates active voices for modwheel/vibrato depth, main volume, pan, expression, and pitch bend. Parsed GS master-volume sysex updates all active voice volumes.

## Dependencies
The file depends on `opl4_local.h`, YRW801 region data, ALSA MIDI controller constants, Linux list operations, spinlocks, delays, I/O status polling, and OPL4 register helpers.

## Integration points
It is called through `opl4_ops` in `opl4_seq.c`. It consumes `snd_yrw801_regions[]` from `yrw801.c` and `volume_boost` from `opl4_seq.c`, and writes hardware registers through `snd_opl4_write()`.

## Risks
Voice allocation steals active voices when all 24 are busy. A note can use two layered voices, reducing polyphony. The code waits for header loading outside the initial lock and then resumes programming, so concurrent users are prevented by sequencer exclusivity rather than local note-level serialization alone. Unsupported GM2 controls are ignored.

## Test/build signals
Runtime signals include all voices damped on reset, note-on selecting the correct YRW801 regions, key-on/misc register writes, controller changes updating active voice registers, voice lists moving between on/off, and master-volume sysex changing attenuation.
