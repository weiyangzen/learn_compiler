# Research: sources/linux/sound/core/seq/seq_ump_convert.h

## Purpose
`seq_ump_convert.h` declares the sequencer delivery conversion interface between UMP and legacy ALSA sequencer clients.

## Important APIs/Data Structures
The declared APIs are `snd_seq_deliver_from_ump()`, `snd_seq_deliver_to_ump()`, and `snd_seq_ump_group_port()`. The functions operate on `struct snd_seq_client`, `struct snd_seq_client_port`, and `struct snd_seq_event`.

## Control Flow
Delivery code calls `snd_seq_deliver_from_ump()` when the source event is UMP and the destination may need protocol or legacy conversion. It calls `snd_seq_deliver_to_ump()` when delivering a legacy event to a UMP-aware destination. `snd_seq_ump_group_port()` maps UMP event group fields to sequencer group-port numbers.

## Dependencies
The header includes `seq_clientmgr.h` and `seq_ports.h`, coupling it to internal sequencer client and port representations.

## Integration Points
This is the narrow interface between general sequencer dispatch and the large conversion implementation in `seq_ump_convert.c`. UMP-aware port metadata and client protocol flags drive its behavior.

## Risks
Because the header exposes internal client/port pointers, it is not a stable userspace-facing API. Callers must pass a destination port with valid UMP group and MIDI1/MIDI2 metadata or conversion can choose the wrong packet format.

## Test/Build Signals
Build coverage requires UMP sequencer conversion paths. Runtime tests should verify the group-port helper for UMP, groupless UMP, and non-UMP events, plus delivery through both conversion directions.
