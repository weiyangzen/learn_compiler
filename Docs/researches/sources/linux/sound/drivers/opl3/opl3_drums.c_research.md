# Research: sources/linux/sound/drivers/opl3/opl3_drums.c

## Purpose
`opl3_drums.c` implements internal OPL2/OPL3 percussion mode support for MIDI drum notes. It maps General MIDI drum notes to the limited OPL percussion voices and programs their fixed operator parameters.

## Important APIs/data structures
- `snd_opl3_drum_table[]` maps MIDI notes 35-81 to OPL percussion bits.
- `struct snd_opl3_drum_voice` describes operator parameters for a drum voice.
- `struct snd_opl3_drum_note` describes fixed pitch registers for drum voices.
- Public functions are `snd_opl3_load_drums()` and `snd_opl3_drum_switch()`.

## Control flow
When internal drums are enabled by the sequencer path, `snd_opl3_load_drums()` writes fixed operator and pitch settings for bass drum, hi-hat, snare, tom, and cymbal. On note events, `snd_opl3_drum_switch()` validates the note range, maps the note to an OPL percussion bit, optionally updates volume and pan for the corresponding operator, toggles the bit in `opl3->drum_reg`, and writes `OPL3_REG_PERCUSSION`.

## Dependencies
The file depends on `opl3_voice.h`, `snd_opl3_regmap`, `snd_opl3_calc_volume()`, the OPL3 register/bit definitions, and the `struct snd_opl3` command callback.

## Integration points
The integration point is `opl3_seq.c`: when `use_internal_drums` is enabled, sequencer setup marks voices 6-8 unavailable to melodic allocation, loads drum defaults, enables percussion mode, and routes drum-channel note events to `snd_opl3_drum_switch()` from `opl3_midi.c`.

## Risks
The OPL percussion hardware can only represent a small set of simultaneous drum voices, so many MIDI drum notes collapse to the same bit and can cut each other off. The code assumes callers hold appropriate OPL3 voice/register locking. It only uses the left register block and cannot provide full GM percussion fidelity.

## Test/build signals
Build coverage requires `snd-opl3-synth-y`. Runtime validation is through the sequencer with `use_internal_drums=1`, confirming that drum-channel note on/off toggles `OPL3_REG_PERCUSSION`, voices 6-8 are reserved, and melodic notes still allocate outside those voices.
