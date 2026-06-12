# Research: sources/linux/sound/drivers/opl3/opl3_midi.c

## Purpose
`opl3_midi.c` translates ALSA sequencer MIDI channel events into OPL2/OPL3 FM voice allocation and register programming. It handles note on/off, pitch, volume, pan, controllers, NRPNs, sysex hooks, and delayed fixed-duration notes.

## Important APIs/data structures
- `snd_opl3_note_on/off()`, `snd_opl3_key_press()`, `snd_opl3_terminate_note()`, `snd_opl3_control()`, `snd_opl3_nrpn()`, and `snd_opl3_sysex()` form the `snd_midi_op` implementation.
- `opl3_get_voice()` chooses a free or least-cost voice for 2-op or 4-op instruments.
- `snd_opl3_calc_volume()` converts MIDI velocity/channel volume/expression to FM total-level register values.
- `snd_opl3_timer_func()` handles delayed note-off events for fixed-duration patches.

## Control flow
For note-on events, the code chooses program/bank from either sequencer mode or OSS synth mode, optionally routes drum-channel notes to internal percussion support, finds a loaded FM patch, allocates an OPL voice, kills any old voice occupying that slot, configures 2-op/4-op connection bits, writes operator parameters, calculates pitch and channel pan/volume, keys on the voice, and records voice ownership. Note-off and termination paths find matching voices and clear key-on state. Controller paths update volume, pitch, pan, and other live state for matching voices.

## Dependencies
This file depends on `opl3_voice.h`, loaded patch data from `opl3_synth.c`, OPL register definitions, ALSA MIDI channel helpers, timer/jiffies behavior, and the `struct snd_opl3` command callback.

## Integration points
`opl3_seq.c` exposes these functions through `opl3_ops` to the ALSA sequencer, and `opl3_oss.c` reuses the same event operations for OSS sequencer emulation. `opl3_drums.c` is invoked when internal percussion mode is enabled.

## Risks
Voice stealing is cost-based and can terminate audible notes. Four-operator allocation depends on paired voice indexes and accurate `SNDRV_OPL3_ST_NOT_AVAIL` state. Patch absence silently drops notes. The delayed note-off system uses jiffies equality checks and timer rescheduling, so missed state updates can leave voices active. Register programming runs under `voice_lock`, so command callbacks must remain safe in that context.

## Test/build signals
Build as part of `snd-opl3-synth`. Runtime validation requires loading SBI/OPL patches, playing melodic and drum-channel MIDI through the ALSA sequencer, testing pitch bend and volume/pan controllers, and confirming note-off/termination reliably clears hardware key-on bits.
