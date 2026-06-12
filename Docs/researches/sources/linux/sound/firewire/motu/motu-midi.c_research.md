# Research: sources/linux/sound/firewire/motu/motu-midi.c

## Purpose

Creates the MOTU rawmidi interface and maps MIDI open/close/trigger operations to the shared MOTU duplex stream.

## Important APIs and Data Structures

Public entry point is `snd_motu_create_midi_devices()`. Local callbacks are `midi_open()`, `midi_close()`, capture/playback triggers, and substream naming. Triggers call `amdtp_motu_midi_trigger()` on tx or rx streams.

## Control Flow

Opening a MIDI substream takes the stream lock, reserves duplex streaming at the current rate, increments `substreams_counter`, and starts the stream. Closing decrements the counter, stops streams when unused, and releases the lock. Device creation exposes one input and one output rawmidi port.

## Dependencies

Depends on `motu.h`, MOTU stream helpers, ALSA rawmidi APIs, and `amdtp-motu.c` MIDI trigger support.

## Integration Points

This file is the ALSA MIDI face of the MOTU streaming engine; MIDI-only use still starts isochronous duplex streaming so packet MIDI slots are available.

## Risks

The device exposes fixed one-in/one-out ports here. Open failure paths must release the stream lock. Triggers are protected by `motu->lock` while updating stream protocol MIDI pointers.

## Test and Build Signals

Signals include rawmidi creation, MIDI-only stream start/stop, correct duplex info flags, and successful byte transfer through MOTU packet MIDI offsets.
