# Research: sources/linux/sound/drivers/opl3/opl3_oss.c

## Purpose
`opl3_oss.c` provides OSS sequencer emulation integration for the OPL3 FM synth. It registers an OSS synth endpoint, creates an OSS-facing sequencer port, loads legacy patch records, and maps OSS operations onto the shared OPL3 synth core.

## Important APIs/data structures
- `oss_callback` supplies open, close, ioctl, load_patch, and reset callbacks to OSS sequencer registration.
- `snd_opl3_init_seq_oss()` creates an `SNDRV_SEQ_DEV_ID_OSS` device and fills `struct snd_seq_oss_reg`.
- `snd_opl3_oss_create_port()` allocates an OSS MIDI channel set and attaches a sequencer port.
- `snd_opl3_load_patch_seq_oss()` converts `FM_PATCH`/`OPL3_PATCH` records into `snd_opl3_load_patch()` calls.

## Control flow
Sequencer setup calls `snd_opl3_init_seq_oss()` when OSS support is configured. OSS open performs normal OPL3 synth setup, records the sequencer address, takes a module reference, and switches to synth mode. Patch loads validate format and instrument index, copy the user patch, synthesize a simple patch name, and load it into bank 127. Close cleans up the synth and drops the module reference.

## Dependencies
The file depends on `CONFIG_SND_SEQUENCER_OSS`, ALSA seq-oss types, `opl3_voice.h`, `snd_opl3_synth_setup/cleanup()`, `snd_opl3_load_patch()`, and common `opl3_ops` MIDI handlers.

## Integration points
It is conditionally included by the OPL3 Makefile. The header `opl3_voice.h` provides no-op macros when OSS support is disabled, allowing sequencer code to compile regardless of the config.

## Risks
The `snd_opl3_init_seq_oss()` registration path appears to call `snd_device_register()` only when `snd_opl3_oss_create_port()` returns nonzero, which is counterintuitive and may be a latent logic issue. OSS patch names are generated rather than preserving user names. Legacy ioctls are intentionally limited and some return fixed values.

## Test/build signals
Build both with and without `CONFIG_SND_SEQUENCER_OSS`. Runtime signals include OSS synth registration, successful OSS open/close, legacy patch loading, and event delivery through the OSS port into the shared OPL3 MIDI handlers.
