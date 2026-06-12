# Research: sources/linux/sound/core/seq/oss/seq_oss_midi.c

Purpose

This file discovers ALSA sequencer MIDI ports and exposes them as OSS MIDI devices. It tracks registration, open/close state, per-device event parsers, input delivery to OSS read queues, output dispatch to ALSA MIDI ports, reset behavior, and proc/info reporting.

Important APIs/Data Structures

- `struct seq_oss_midi` tracks one mapped MIDI port: ALSA address, capabilities, opened flags, name, use lock, and MIDI event parser.
- Global state includes `midi_devs`, `max_midi_devs`, and `register_lock`.
- Public APIs include setup/cleanup, open/close/open_all, reset, lookup/check port, clear_all, make_info, putc, input, filemode info, and proc info readers.
- MIDI byte/event conversion uses `snd_midi_event` helpers from `seq_midi_event`.

Control Flow

Port discovery scans ALSA sequencer ports and registers compatible MIDI endpoints in the OSS table. Per-open setup copies available devices into `seq_oss_devinfo`. Output sends OSS MIDI bytes/events through a parser, fills ALSA event addresses, and dispatches them to destination ports. Input receives ALSA events, decodes them into MIDI bytes, and places them into the OSS read queue. Cleanup closes opened devices and releases parser state.

Dependencies

It depends on ALSA sequencer port information, MIDI event parsing helpers, read queue and timer support, shared OSS device state, use locks, init/slab/nospec kernel helpers, and OSS MIDI ABI structures.

Integration Points

`seq_oss_init.c` calls lookup and reacts to system port announcements. `seq_oss_event.c` and `seq_oss_rw.c` use MIDI helpers for event destinations and byte output. `seq_oss_ioctl.c` asks this file for `midi_info`. `seq_oss_synth.c` maps MIDI devices as synth-like devices for music mode.

Risks

Mapped device indexes must be bounds-checked and protected against concurrent port removal. Parser state can be corrupted if open/close and input/output race. Capability filtering must avoid exposing non-MIDI or inaccessible ports. Sysex and partial MIDI byte streams require careful queue handling.

Test/Build Signals

Test with sequencer MIDI ports appearing and disappearing, OSS `SNDCTL_SEQ_TESTMIDI`, MIDI info queries, byte writes, note/controller events, sysex input, and reset. Build requires `CONFIG_SND_SEQUENCER_OSS` and selected `SND_SEQ_MIDI_EVENT`.
