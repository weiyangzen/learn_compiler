# Research: sources/linux/sound/firewire/fireworks/fireworks_midi.c

## Purpose

Creates Fireworks rawmidi ports and maps MIDI open/close/trigger operations to the shared duplex AM824 stream.

## Important APIs and Data Structures

Public entry point is `snd_efw_create_midi_devices()`. Local callbacks are `midi_open()`, `midi_close()`, capture/playback triggers, and `set_midi_substream_names()`. Triggers call `amdtp_am824_midi_trigger()` on tx or rx streams.

## Control Flow

Opening a MIDI substream takes the stream lock, reserves duplex streaming at the current rate, increments `substreams_counter`, and starts streaming. Closing decrements the counter, stops duplex if no users remain, and releases the lock. Trigger callbacks attach/detach rawmidi substreams to AM824 MIDI ports.

## Dependencies

Depends on Fireworks stream helpers, ALSA rawmidi APIs, and `amdtp-am824` MIDI handling.

## Integration Points

Integrates MIDI with the same duplex stream engine used by PCM, so MIDI-only operation still reserves and starts isochronous streams.

## Risks

Counter imbalance during open failure would leave streams active or locked. MIDI port counts come from hardware info and must fit fixed maxima from the header.

## Test and Build Signals

Signals include rawmidi port creation only when supported, MIDI-only stream start/stop, duplex MIDI flags, and correct trigger delivery per port.
