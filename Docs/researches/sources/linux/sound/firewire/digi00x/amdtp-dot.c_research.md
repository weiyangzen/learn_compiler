# Research: sources/linux/sound/firewire/digi00x/amdtp-dot.c

## Purpose
This file implements the custom AMDTP-DOT payload protocol for Digidesign Digi 002/003 devices, including PCM packing, MIDI packing, and the Digi 003 audio byte scrambling algorithm.

## Important APIs/Data Structures
`struct amdtp_dot` stores PCM channel count, DOT scrambling state, MIDI substream pointers, and MIDI FIFO accounting. `dot_scrt()` and `dot_encode_step()` implement the discovered Digi 003 encoding. Public functions include `amdtp_dot_init()`, `amdtp_dot_set_parameters()`, `amdtp_dot_add_pcm_hw_constraints()`, `amdtp_dot_midi_trigger()`, and `amdtp_dot_reset()`.

## Control Flow
Initialization selects incoming or outgoing payload processors and calls `amdtp_stream_init()` with nonblocking, SYT-unaware flags. Parameter setup reserves one data channel for MIDI plus PCM channels. Outgoing processing writes PCM or silence, encodes DOT bytes, and inserts MIDI messages with per-port rate limiting. Incoming processing reads PCM and dispatches MIDI messages to rawmidi.

## Dependencies
The file depends on Digi00x shared declarations, ALSA PCM/rawmidi APIs, AM824 rate tables, and generic AMDTP stream callbacks.

## Integration Points
Digi00x stream, PCM, and MIDI code call the public AMDTP-DOT helpers. MIDI port mapping supports physical ports and a console/control port.

## Risks
The reverse-engineered DOT scrambling state must reset at stream starts. MIDI FIFO limits are estimated for unknown hardware sizes. Incorrect port encoding breaks console or physical MIDI routing.

## Test/Build Signals
Runtime signals include 24-bit-in-32-bit PCM constraints, audible PCM playback/capture, stable Digi 003 output without scrambled noise, and MIDI I/O on physical and console ports.
