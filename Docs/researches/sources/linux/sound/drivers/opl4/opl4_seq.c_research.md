# Research: sources/linux/sound/drivers/opl4/opl4_seq.c

## Purpose
This file registers the ALSA sequencer interface for the OPL4 wavetable synth. It verifies YRW801 ROM presence, creates a kernel sequencer client and MIDI-compatible port, manages exclusive synth use, and forwards MIDI events to the OPL4 synth renderer.

## Important APIs/data structures
- `volume_boost` is a module parameter used by `opl4_synth.c` to raise wavetable volume.
- `snd_opl4_seq_use()` and `snd_opl4_seq_unuse()` manage exclusive use, module refcounting, and synth reset/shutdown.
- `opl4_ops` maps MIDI operations to OPL4 note, control, terminate, and sysex handlers.
- `snd_opl4_seq_probe()` creates the channel set, kernel client, and writable sequencer port.
- `opl4_seq_driver` registers against `SNDRV_SEQ_DEV_ID_OPL4`.

## Control flow
Probe receives a `struct snd_opl4 *`, confirms that the YRW801 ROM is present, allocates 16 MIDI channels, creates a kernel client named `OPL4 Wavetable`, attaches a write/subscription sequencer port, and stores client/port IDs in the channel set. Subscribe use locks `access_mutex`, rejects concurrent users, optionally pins the card module, then resets all synth voices. Unuse shuts down active voices, decrements use count, and releases the module. Incoming sequencer events are processed by `snd_midi_process_event()` with `opl4_ops`.

## Dependencies
The file depends on ALSA sequencer and MIDI channel APIs, module refcounting, `opl4_local.h`, YRW801 detection, and synth functions from `opl4_synth.c`.

## Integration points
`opl4_lib.c` creates the sequencer device that this driver probes. The resulting port is the user-facing ALSA sequencer endpoint for OPL4 wavetable playback and feeds `opl4_synth.c`.

## Risks
Sequencer probe fails if the YRW801 ROM signature is absent, so cards with other ROMs or SRAM sample sets are not supported. Exclusive use is tracked under `access_mutex`; a failure after incrementing `used` in the non-system module-get path can leave use state inconsistent. `volume_boost` is writable at runtime and can alter attenuation calculations during playback.

## Test/build signals
Build requires `CONFIG_SND_OPL4_LIB_SEQ`. Runtime signals include YRW801 detection, creation of `OPL4 Wavetable` client and `OPL4 Wavetable Port`, successful subscribe/unsubscribe, voice reset on use, and MIDI notes reaching the wavetable synth.
