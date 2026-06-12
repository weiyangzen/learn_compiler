# Research: sources/linux/sound/firewire/motu/motu-register-dsp-message-parser.c

## Purpose
This file parses isochronous register-DSP messages emitted by MOTU models whose DSP state is controlled through register transactions. It caches mixer, output, input, and meter state, and queues user-visible parameter-change events.

## Important APIs/Data Structures
The exported APIs allocate/init the parser, parse AMDTP packet descriptors, copy meter/parameter snapshots, count queued events, and copy one event. The private `struct msg_parser` holds a spinlock, meter and parameter snapshots from FireWire UAPI structures, channel-tracking state, and a 16-entry ring of packed event words.

## Control Flow
`snd_motu_register_dsp_message_parser_new()` allocates parser state and enables a meter-position quirk for 4pre and Audio Express. `parse()` walks packet descriptors and data blocks, extracts message type/value bytes, updates the appropriate cached DSP field, and queues an event only when the cached value changes and hwdep is open. Meter messages update level data but intentionally do not disturb sequencing for other message types. Copy helpers take the spinlock and snapshot state for userspace.

## Dependencies
The parser depends on MOTU stream packet layout, `amdtp_stream_next_packet_desc()`, ALSA FireWire MOTU UAPI structures, `motu->hwdep`, and the wait queue used by hwdep readers.

## Integration Points
`motu.c` allocates this parser for specs with `SND_MOTU_SPEC_REGISTER_DSP`. `motu-stream.c` initializes it before stream start. The AMDTP MOTU layer calls the parse function for incoming transmit-stream packets, and hwdep code consumes meters, parameters, and queued events.

## Risks
The event queue has no overrun check, so fast state changes can overwrite unread events. Parser sequencing is heuristic and depends on message ordering. Some message types are documented as unknown or nonfunctional, so state coverage is incomplete.

## Test/Build Signals
There are no unit tests. Build coverage is from the MOTU driver. Runtime signals include hwdep event delivery while manipulating hardware controls, stable meter snapshots, and no parser crashes across model-specific byte-position quirks.
