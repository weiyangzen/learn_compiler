# Research: sources/linux/sound/firewire/bebob/bebob_midi.c

## Purpose
This file creates and operates ALSA rawmidi devices for BeBoB MIDI ports carried inside AM824 streams.

## Important APIs/Data Structures
It defines rawmidi capture and playback ops. `snd_bebob_create_midi_devices()` creates one rawmidi device sized from `midi_input_ports` and `midi_output_ports`. MIDI triggers call `amdtp_am824_midi_trigger()` on TX or RX streams.

## Control Flow
`midi_open()` takes the BeBoB stream lock, reserves duplex resources at the current rate, increments `substreams_counter`, and starts streaming. `midi_close()` decrements the counter, stops duplex streaming when appropriate, and releases the stream lock. Trigger callbacks attach or detach substreams under the spinlock.

## Dependencies
The file depends on ALSA rawmidi APIs, BeBoB stream lifecycle helpers, AM824 MIDI support, and the shared BeBoB lock/mutex fields.

## Integration Points
MIDI uses the same duplex AMDTP domain as PCM. It can start streaming even without an open PCM substream, which is why reservation accepts rate and period values of zero.

## Risks
Open failure must release the stream lock or future opens will be blocked. MIDI port numbers must match stream-discovered channel positions. Shared `substreams_counter` couples MIDI and PCM lifetimes.

## Test/Build Signals
Runtime signals include rawmidi device creation only when ports were discovered, successful MIDI open/close without leaks in `substreams_counter`, and transmitted/received MIDI bytes through AM824 callbacks.
