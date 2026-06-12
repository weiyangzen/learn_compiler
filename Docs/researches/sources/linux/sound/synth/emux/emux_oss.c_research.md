# Research: sources/linux/sound/synth/emux/emux_oss.c

## Purpose
Implements OSS sequencer compatibility for EMUX wavetable synths. It registers an OSS synth device, creates transient OSS ports, loads OSS/GUS/soundfont patches, handles OSS ioctls, and translates OSS private events into EMUX or GUS-style controls.

## Important APIs/data structures
- `oss_callback` provides open, close, ioctl, load_patch, and reset callbacks for `SNDRV_SEQ_DEV_ID_OSS`.
- `snd_emux_init_seq_oss()` and `snd_emux_detach_seq_oss()` register/unregister the OSS synth device.
- `snd_emux_open_seq_oss()` creates a 32-channel OSS port and stores it in `arg->private_data`.
- `emuspec_control()` handles AWE/EMUX private controls; `gusspec_control()` handles selected GUS controls.
- `fake_event()` injects MIDI controller events into the normal EMUX event path.

## Control flow
- Init creates a sequencer device with synth type `SYNTH_TYPE_SAMPLE`, subtype `SAMPLE_TYPE_AWE32`, voice count, callbacks, and private EMUX pointer.
- OSS open increments EMUX usage, creates a specific sequencer port, fills OSS address fields, sets MIDI or synth mode, and resets the port.
- Close stops sounds, checks soundfont client state, detaches the port, and decrements EMUX usage.
- Raw OSS events of type `SNDRV_SEQ_EVENT_OSS` with private marker `0xfe` dispatch to EMUX-specific or GUS-specific control handlers.

## Dependencies
- ALSA OSS sequencer registration, userspace copy helpers, core MIDI constants, ultrasound command definitions, and EMUX internals.
- Soundfont APIs for GUS patch and soundfont patch loading.

## Integration points
- Included in the EMUX module only when `CONFIG_SND_SEQUENCER_OSS` is set.
- Uses `snd_emux_create_port()` from `emux_seq.c`, effect functions from `emux_effect.c`, and voice update/terminate functions from `emux_synth.c`.
- Delegates unknown EMUX private commands to `emu->ops.oss_ioctl` when present.

## Risks
- Several private events reinterpret raw event bytes through unaligned casts to `short`, `unsigned short`, or `int`; architecture alignment must be considered.
- OSS ports are transient and rely on close paths to detach sequencer ports and release module references.
- Some GUS and EMUX commands are intentionally unsupported or commented out, so compatibility is partial.

## Test/build signals
- Build requires `CONFIG_SND_SEQUENCER_OSS`.
- Runtime tests should open/close OSS synth, load GUS and soundfont patches, issue memory/reset ioctls, and send private effect/channel-mode/drum-channel events.
- Verify that non-OSS events entering the OSS port fall through to the normal MIDI event processor.
