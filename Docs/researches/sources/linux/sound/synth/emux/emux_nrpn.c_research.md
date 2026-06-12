# Research: sources/linux/sound/synth/emux/emux_nrpn.c

## Purpose
Translates MIDI NRPN, XG controller, and selected SysEx events into EMUX raw effects or port updates for AWE/GS/XG-compatible behavior.

## Important APIs/data structures
- `struct nrpn_conv_table` maps a MIDI control number to an `EMUX_FX_*` effect and conversion function.
- `awe_effects[]`, `gs_effects[]`, and `xg_effects[]` define conversion tables for AWE32 NRPN, GS NRPN, and XG controllers.
- Conversion helpers map user-scale values into soundfont/EMU parameter units.
- `snd_emux_nrpn()`, `snd_emux_xg_control()`, and `snd_emux_sysex()` are the external callbacks declared in `emux_voice.h`.

## Control flow
- MIDI NRPN handling first recognizes AWE32-specific NRPNs using MSB 127 and LSB 0-26, combines data-entry MSB/LSB, centers around 8192, and sets raw effects.
- In GS mode, NRPN MSB 1 maps selected LSB controls to additive effects using only data-entry MSB.
- XG controller handling maps selected control IDs to additive effects whenever called by `emux_synth.c`.
- SysEx handling updates port volume for GS master volume and delegates other parsed SysEx messages to `emu->ops.sysex` when available.

## Dependencies
- MIDI constants from `<sound/asoundef.h>`.
- EMUX effect API from `emux_voice.h`, notably `snd_emux_send_effect()` and `snd_emux_update_port()`.
- Soundfont conversion helpers such as `snd_sf_calc_parm_delay()`.

## Integration points
- `emux_seq.c` installs these callbacks into `struct snd_midi_op`.
- `emux_synth.c` calls `snd_emux_xg_control()` after generic controller handling in XG mode.
- Hardware-specific SysEx handling remains pluggable through `emu->ops.sysex`.

## Risks
- Several mappings are marked experimental in comments, so exact sonic compatibility with GS/XG hardware is not guaranteed.
- Values are integer-scaled and often centered around 64 or 8192; boundary tests are important to avoid wrap or clipping surprises.
- Raw effect support must be available for translated effects to have an effect.

## Test/build signals
- Unit-style MIDI event tests should verify AWE, GS, and XG controls produce expected `EMUX_FX_*` calls.
- SysEx tests should verify GS master volume triggers `SNDRV_EMUX_UPDATE_VOLUME` and unknown parsed events delegate to hardware ops.
