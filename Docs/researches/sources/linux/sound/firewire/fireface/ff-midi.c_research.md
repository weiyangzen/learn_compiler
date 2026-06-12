# Research: sources/linux/sound/firewire/fireface/ff-midi.c

## Purpose

Creates Fireface rawmidi devices and connects ALSA MIDI substreams to Fireface asynchronous MIDI transaction handling.

## Important APIs and Data Structures

Public entry point is `snd_ff_create_midi_devices()`. Playback-open initializes per-port sysex/error state and stores `rx_midi_substreams`; capture trigger stores `tx_midi_substreams`; playback trigger schedules per-port work items.

## Control Flow

Device creation uses model-specific MIDI port counts. Capture trigger enables inbound MIDI delivery from async transaction handlers. Playback trigger schedules work that later packs and sends MIDI bytes through protocol-specific transaction code.

## Dependencies

Depends on `ff.h`, ALSA rawmidi APIs, work structs initialized in `ff-transaction.c`, and protocol-specific MIDI packing in `ff-protocol-former.c` or `ff-protocol-latter.c`.

## Integration Points

This is the ALSA rawmidi face of the Fireface transaction subsystem. It names substreams from the ALSA card shortname and advertises duplex MIDI.

## Risks

Playback close must cancel work before clearing substreams. Error state can suppress later scheduling. Port counts must not exceed fixed arrays in `struct snd_ff`.

## Test and Build Signals

Signals include rawmidi device creation, correct port naming, MIDI capture delivery, playback scheduling, and no workqueue use-after-close.
