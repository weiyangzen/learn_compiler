# Research: sources/linux/sound/synth/emux/emux_synth.c

## Purpose
Implements the EMUX MIDI synthesis engine: note allocation, voice setup, note release, pending note-off timer handling, controller-driven updates, voice termination, pitch/volume/pan calculation, bank/zone lookup, and voice lock/unlock helpers.

## Important APIs/data structures
- `snd_emux_note_on()`, `snd_emux_note_off()`, `snd_emux_key_press()`, `snd_emux_control()`, and `snd_emux_terminate_note()` are MIDI emulation callbacks.
- `snd_emux_update_channel()` and `snd_emux_update_port()` recalculate active voices and call hardware update ops.
- `snd_emux_terminate_all()` and `snd_emux_sounds_off_all()` stop voices globally or per port.
- `setup_voice()` copies soundfont zone state into a hardware voice and computes derived parameters.
- `calc_volume()`, `calc_pitch()`, and `calc_pan()` produce hardware-facing attenuation, pitch, cutoff, and panning values.
- `get_zone()` uses soundfont search to map MIDI note/velocity/program/bank to one or more zones.

## Control flow
- Note-on resolves matching soundfont zones, handles exclusive classes, allocates hardware voices through `emu->ops.get_voice`, fills voice fields, prepares optional hardware state, then triggers all standby voices for the channel.
- Note-off finds matching active voices and either releases immediately or marks them pending for a one-jiffy timer if note-off occurs in the same tick as note-on.
- Controller changes dispatch targeted updates for volume, pan, pitch bend, modulation, channel pressure, soft pedal, and XG controls.
- Termination paths run under `emu->voice_lock`, call hardware terminate/free/reset callbacks, and clear voice ownership fields.

## Dependencies
- EMUX internal prototypes and state from `emux_voice.h`.
- MIDI constants from `<sound/asoundef.h>`.
- Hardware-specific `emu->ops` callbacks for voice allocation, prepare, trigger, release, terminate, update, free, reset, and optional pitch shift.
- Soundfont zone search and volume tables.

## Integration points
- Invoked by `emux_seq.c` through the MIDI emulation callback table and by OSS compatibility code for stop/update operations.
- Effect setup and effect-based volume/pitch offsets are included when raw effect support is enabled.
- Exported helpers `snd_emux_terminate_all`, `snd_emux_lock_voice`, and `snd_emux_unlock_voice` are available to hardware drivers.

## Risks
- Voice state transitions are highly concurrent and rely on `voice_lock`; hardware callbacks called under lock must be safe.
- Pending note-off timer behavior depends on `jiffies` equality and can alter very short notes.
- Volume/pan/pitch calculations are table-heavy and clamp aggressively, so changes can have audible compatibility impact.
- `snd_emux_lock_voice()` and unlock accept a voice index without visible bounds checking in this file.

## Test/build signals
- MIDI playback tests should cover polyphony, exclusive drum classes, note-on/off timing, pitch bend, expression, pan, modulation, channel pressure, and all-sounds-off.
- Soundfont tests should cover normal and drum banks, default bank/drum controls, multi-voice zones, and missing-zone silence.
- Concurrency tests should exercise updates while notes are active and teardown with pending timer callbacks.
