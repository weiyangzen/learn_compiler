# Research: sources/linux/sound/firewire/oxfw/oxfw-midi.c

## Purpose
This file exposes standard OXFW AM824 MIDI ports as ALSA rawmidi devices and connects rawmidi triggers to the AMDTP AM824 MIDI transport.

## Important APIs/Data Structures
The exported API is `snd_oxfw_create_midi()`. It uses `struct snd_rawmidi_ops`, `struct snd_rawmidi`, `struct snd_rawmidi_substream`, and `struct snd_oxfw` MIDI port counts.

## Control Flow
Capture and playback open paths acquire the stream lock, reserve the matching duplex stream with current parameters, increment `substreams_count`, and start the duplex stream. Close paths decrement the counter, stop streams if this was the last user, and release the lock. Triggers attach or detach the rawmidi substream to the TX or RX AMDTP stream under spinlock. Device creation allocates rawmidi ports only when at least one input or output port is available and assigns port names.

## Dependencies
The file depends on ALSA rawmidi APIs, OXFW stream lifecycle helpers, AMDTP AM824 MIDI trigger helper, and locking fields from `struct snd_oxfw`.

## Integration Points
`oxfw-stream.c` discovers MIDI-capable stream formats and sets `midi_input_ports`/`midi_output_ports`. `oxfw.c` calls this file after stream and PCM setup. Stream start/stop is shared with PCM users through `substreams_count`.

## Risks
The MIDI open path starts full duplex streaming even for MIDI-only use, so stream resource failures prevent MIDI access. Playback-open error handling increments `substreams_count` before start and does not decrement it if start fails, unlike capture open. Trigger paths assume substream numbers match AMDTP MIDI port indexes.

## Test/Build Signals
Build coverage is via `snd-oxfw.o`. Runtime validation includes rawmidi device enumeration, MIDI in/out while PCM is idle, concurrent PCM/MIDI use, and cleanup after failed stream start.
