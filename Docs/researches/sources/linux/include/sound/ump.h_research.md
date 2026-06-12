# Research: sources/linux/include/sound/ump.h

## Purpose
Declares ALSA Universal MIDI Packet endpoint/block data structures, endpoint operations, sequence integration hooks, protocol switching, and inline helpers for composing and decoding UMP words.

## Important APIs/Data Structures
- Structures: `snd_ump_endpoint`, `snd_ump_block`, `snd_ump_ops`, `ump_cvt_to_ump`, `snd_seq_ump_ops`, `snd_ump_group`, `snd_rawmidi`, `snd_ump_endpoint_info`, `snd_rawmidi_substream`, `snd_rawmidi_file`, `list_head`, `mutex`, and 2 more.
- Functions/helpers: `snd_ump_endpoint_new`, `snd_ump_parse_endpoint`, `snd_ump_block_new`, `snd_ump_receive`, `snd_ump_transmit`, `snd_ump_attach_legacy_rawmidi`, `snd_ump_receive_ump_val`, `snd_ump_switch_protocol`, `snd_ump_update_group_attrs`, `ump_message_type`, `ump_message_group`, `ump_message_status_code`, and 8 more.
- Key macros/constants include `__SOUND_UMP_H`, `rawmidi_to_ump`, `ump_is_groupless_msg`.

## Control Flow
Drivers create an endpoint, optionally parse endpoint discovery data, add function blocks, receive/transmit UMP packets through rawmidi integration, and may attach legacy rawmidi conversion when enabled. Inline helpers decode message type/group/status/channel fields without allocating state.

## Dependencies
Direct includes: `<sound/rawmidi.h>`.

## Integration Points
Bridges ALSA rawmidi, MIDI 2.0 UMP endpoints, sequence clients, and optional legacy MIDI 1.0 rawmidi exposure.

## Risks
UMP bit-field layout and conversion state must match MIDI 2.0 packet encoding; endian, width, or running-status mistakes will silently corrupt MIDI events. Many cross-referenced structures make partial updates risky unless all constructors/parsers are updated together.

## Test/Build Signals
Build coverage is ALSA rawmidi/UMP support. Runtime signals include endpoint creation, function-block enumeration, protocol switching, packet transmit/receive, and MIDI 1.0 conversion round trips.
