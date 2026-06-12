# Research: sources/linux/sound/synth/emux/emux_effect.c

## Purpose
Implements raw effect table support for EMUX voices when `SNDRV_EMUX_USE_RAW_EFFECT` is enabled. It stores per-channel effect overrides, applies them to soundfont voice parameters, updates active voices in real time, and provides OSS effect command compatibility.

## Important APIs/data structures
- `parm_defs[]` maps each `EMUX_FX_*` effect to byte/word type, valid range, offset into `struct soundfont_voice_parm`, and live update flags.
- `struct snd_emux_effect_table` is accessed through `chan->private` and stores effect values plus set/add/off flags.
- `snd_emux_send_effect()` writes one effect, updates playing voices when possible, and calls `snd_emux_update_channel()`.
- `snd_emux_setup_effect()` applies stored channel effects to a newly prepared voice and adjusts sample/loop offsets.
- `snd_emux_create_effect()`, `snd_emux_delete_effect()`, and `snd_emux_clear_effect()` manage per-port effect storage.

## Control flow
- Port creation allocates one effect table per MIDI channel and assigns it to each channel's `private` pointer.
- Effect commands set a value and mode; live-updatable effects patch the corresponding parameter bytes/words for all active voices on the channel under `emu->voice_lock`.
- Voice setup copies soundfont parameters first, then overlays enabled effects before pitch/volume/pan calculation.

## Dependencies
- Internal EMUX declarations from `emux_voice.h`.
- Soundfont parameter layout from ALSA soundfont structures.
- Conditional OSS support uses `snd_emux_send_effect_oss()` only when OSS sequencer support is enabled.

## Integration points
- Called by `emux_seq.c` during port setup/cleanup/reset.
- Called by `emux_synth.c` during note setup and controller handling.
- Called by `emux_nrpn.c` and `emux_oss.c` to translate NRPN, XG, AWE, and GUS controls into EMUX effects.

## Risks
- The code is compiled only under `SNDRV_EMUX_USE_RAW_EFFECT`; consumers must be gated consistently.
- Offsets into `struct soundfont_voice_parm` are low-level and endian-dependent.
- In `snd_emux_send_effect()`, the active-voice loop checks `parm_defs[i].type` instead of `parm_defs[type].type`, which is a suspicious index coupling risk for live updates.
- Additive effects are range-clamped, so extreme controls can flatten modulation.

## Test/build signals
- Build must cover configurations with raw effect support enabled.
- Functional tests should send AWE/GS/XG/OSS effect commands, start notes before and after changes, and verify active voice updates.
- Edge tests should cover signed byte effects, sample/loop coarse offsets, and endian alignment.
