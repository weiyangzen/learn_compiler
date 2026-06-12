# Research: sources/linux/sound/firewire/digi00x/digi00x-midi.c

## Purpose
This file creates and operates ALSA rawmidi devices for Digi00x physical MIDI ports and optional console/control MIDI.

## Important APIs/Data Structures
Rawmidi ops wrap Digi00x stream lifecycle. `add_substream_pair()` creates a duplex rawmidi device for either physical ports or console control. Trigger callbacks map rawmidi device 0 to physical port numbers and other devices to DOT port 2.

## Control Flow
Open takes the Digi00x stream lock, reserves duplex resources at the current rate, increments `substreams_counter`, and starts streaming. Close decrements the counter, stops streams when appropriate, and releases the lock. Capture/playback triggers attach or detach rawmidi substreams through `amdtp_dot_midi_trigger()`.

## Dependencies
The file depends on `digi00x.h`, ALSA rawmidi APIs, Digi00x stream lifecycle helpers, and the AMDTP-DOT MIDI trigger API.

## Integration Points
`snd_dg00x_create_midi_devices()` always adds physical MIDI ports and adds a console pair when `is_console` is true. The custom DOT protocol carries these MIDI bytes in stream payloads.

## Risks
The label selection in `add_substream_pair()` appears inverted: non-console devices use a “control” label and console devices use “MIDI”. Port mapping assumes console/control always uses DOT port 2.

## Test/Build Signals
Runtime signals include rawmidi device creation, successful MIDI-trigger attachment to DOT streams, correct physical/console port routing, and clean stream start/stop around MIDI-only use.
