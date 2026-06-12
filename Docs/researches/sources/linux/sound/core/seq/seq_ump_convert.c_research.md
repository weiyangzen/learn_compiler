# Research: sources/linux/sound/core/seq/seq_ump_convert.c

## Purpose
`seq_ump_convert.c` converts ALSA sequencer events between legacy MIDI event format and UMP format, including MIDI 1.0 UMP, MIDI 2.0 UMP, system messages, SysEx7, group rewriting, and group filtering.

## Important APIs/Data Structures
Exported APIs are `snd_seq_deliver_from_ump()`, `snd_seq_deliver_to_ump()`, and `snd_seq_ump_group_port()`. Internal conversion tables map UMP statuses and sequencer event types to encoder/decoder functions. Per-port `ump_cvt_to_ump_bank` state tracks bank-select and RPN/NRPN controller sequences for MIDI2 conversion.

## Control Flow
For UMP sources, `snd_seq_deliver_from_ump()` filters by destination group mask, converts MIDI1 UMP to MIDI2 or MIDI2 to MIDI1 when the destination is UMP with a different protocol, rewrites groups when a destination group port requires it, or downgrades to legacy sequencer events for non-UMP clients. For legacy sources, `snd_seq_deliver_to_ump()` converts SysEx to UMP SysEx7 packets, otherwise encodes to MIDI2 UMP for MIDI2 destinations or MIDI1 UMP for MIDI1 destinations.

## Dependencies
The file depends on UMP message layout helpers, ALSA sequencer client/port internals, `__snd_seq_deliver_single_event()` from client manager code, and variable-event expansion helpers from `seq_memory.c`.

## Integration Points
Sequencer delivery code calls these functions when source and destination clients differ in legacy/UMP capability. UMP group metadata comes from `seq_ports.h` and endpoint/group ports created in `seq_ump_client.c`.

## Risks
Resolution changes are lossy when downscaling MIDI2 16/32-bit values to MIDI1 7/14-bit values. Controller-bank and RPN/NRPN conversion is stateful per port/channel and can be affected by dropped or reordered CC events. SysEx conversion chunks by event expansion offsets and must handle start/end markers carefully to avoid malformed UMP packets.

## Test/Build Signals
High-value signals include MIDI1-to-MIDI2 note/control/program conversion, MIDI2-to-MIDI1 bank-select emission, RPN/NRPN state flushing, SysEx7 packetization/reassembly, group filter drops, group rewriting, and non-UMP legacy delivery.
