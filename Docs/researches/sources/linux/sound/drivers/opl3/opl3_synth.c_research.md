# Research: sources/linux/sound/drivers/opl3/opl3_synth.c

## Purpose
`opl3_synth.c` implements the hwdep programming interface and patch database for OPL2/OPL3 FM synthesis. It also implements direct `SNDRV_DM_FM_IOCTL_*` register-level operations for applications that program FM voices manually.

## Important APIs/data structures
- `snd_opl3_regmap` maps OPL voice/operator numbers to register offsets and is exported.
- Hwdep callbacks are `snd_opl3_open()`, `snd_opl3_ioctl()`, `snd_opl3_release()`, and, with sequencer support, `snd_opl3_write()`.
- Patch APIs are `snd_opl3_load_patch()`, `snd_opl3_find_patch()`, and `snd_opl3_clear_patches()`.
- Direct control helpers are `snd_opl3_play_note()`, `snd_opl3_set_voice()`, `snd_opl3_set_params()`, `snd_opl3_set_mode()`, and `snd_opl3_set_connection()`.

## Control flow
Hwdep ioctls copy user structures, validate command type, and either return FM state, reset the chip, play a note, set operator parameters, set global parameters, switch OPL2/OPL3 mode, or configure 4-op connections. Patch writes parse SBI-style records, determine 2-op or 4-op patch type, and insert/update a hash-table patch entry. Reset silences all voices, clears key-on bits, returns to OPL2 mode, enables wave select, and disables percussion.

## Dependencies
The file depends on ALSA hwdep/user-copy APIs, OPL register definitions from `<sound/opl3.h>`, FM patch formats from `<sound/asound_fm.h>`, nospec array indexing, and Linux memory allocation.

## Integration points
`opl3_lib.c` wires these functions into the hwdep object. `opl3_midi.c` consumes loaded patches for sequencer playback. `opl3_drums.c` and other OPL3 files use the exported register map.

## Risks
Direct hwdep operations can reprogram hardware while sequencer use must remain exclusive; correctness depends on the higher-level `hwdep->used` protocol. Patch hash keys are simple and can cluster. User-provided patch data is trusted after fixed-size copy. Mode changes clear connection state but do not fully reinitialize all voice bookkeeping unless callers reset/setup around them.

## Test/build signals
Build with `CONFIG_SND_OPL3_LIB`, and with sequencer support for patch-write paths. Runtime tests should cover FM info/reset ioctls, direct voice programming, OPL3-mode rejection on OPL2 hardware, SBI patch loading, patch lookup/clear, and clean reset on hwdep release.
