# Research: sources/linux/sound/drivers/opl3/opl3_seq.c

## Purpose
`opl3_seq.c` implements the ALSA sequencer device driver for OPL2/OPL3 FM synthesis. It creates a kernel sequencer client and MIDI-compatible write port, manages exclusive synth use, and routes sequencer events to the OPL3 MIDI engine.

## Important APIs/data structures
- `use_internal_drums` is a module parameter controlling whether the OPL percussion mode is used.
- `snd_opl3_synth_setup()` and `snd_opl3_synth_cleanup()` manage exclusive hwdep use, voice state, timers, and reset.
- `opl3_ops` is the MIDI operation table backed by `opl3_midi.c`.
- `snd_opl3_seq_probe()` and `snd_opl3_seq_remove()` are the `struct snd_seq_driver` hooks.

## Control flow
Seq probe retrieves the `struct snd_opl3 *` from the seq device, creates a kernel sequencer client, attaches a write/subscription port with MIDI channel state, initializes the system timer used for delayed note-off, and optionally initializes OSS emulation. On port subscription, setup resets the chip, initializes voice bookkeeping, optionally reserves percussion voices and loads drum defaults, takes a module reference for non-system clients, and sets sequencer mode. Unsubscription cleans up, resets hardware, releases exclusive use, wakes waiters, and drops the module reference.

## Dependencies
The file depends on ALSA sequencer core, MIDI channel helpers, module refcounting, OPL3 hwdep state, `opl3_voice.h`, and optional OSS sequencer support.

## Integration points
Low-level OPL3 creation allocates an `SNDRV_SEQ_DEV_ID_OPL3` seq device; this module binds to it with `module_snd_seq_driver()`. It exports the MIDI port that user-space sequencer clients write to after loading FM patches through hwdep or OSS tooling.

## Risks
The sequencer port enforces exclusive hardware use through the hwdep `used` flag, so interactions with direct hwdep clients are sensitive to cleanup correctness. If module reference acquisition fails after synth setup in `snd_opl3_synth_use()`, setup cleanup is not performed in that function. Internal drum mode permanently removes three melodic voices while subscribed.

## Test/build signals
Build with `CONFIG_SND_OPL3_LIB_SEQ` and optional OSS support. Runtime validation should show an OPL FM sequencer client/port, successful subscription/unsubscription, module refcount stability, drum mode behavior when enabled, and event-to-register programming through MIDI playback.
