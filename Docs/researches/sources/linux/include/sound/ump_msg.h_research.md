# Research: sources/linux/include/sound/ump_msg.h

## Purpose
Defines packed C representations and constants for MIDI 1.0/2.0 Universal MIDI Packet channel voice, system, and stream messages.

## Important APIs/Data Structures
- Structures: `snd_ump_midi1_msg_note`, `snd_ump_midi1_msg_paf`, `snd_ump_midi1_msg_cc`, `snd_ump_midi1_msg_program`, `snd_ump_midi1_msg_caf`, `snd_ump_midi1_msg_pitchbend`, `snd_ump_system_msg`, `snd_ump_midi2_msg_note`, `snd_ump_midi2_msg_paf`, `snd_ump_midi2_msg_pernote_cc`, `snd_ump_midi2_msg_pernote_mgmt`, `snd_ump_midi2_msg_cc`, and 12 more.
- Unions: `snd_ump_midi1_msg`, `snd_ump_midi2_msg`, `snd_ump_stream_msg`.
- Key macros/constants include `__SOUND_UMP_MSG_H`.

## Control Flow
Code constructs or decodes UMP messages by selecting the correct struct/union for message type and using bit fields for status, group, channel, note, controller, program, pitch, endpoint, function-block, and stream-configuration data.

## Dependencies
No direct `#include` dependencies are declared; the header relies on includers or primitive C definitions where applicable.

## Integration Points
Included by UMP conversion and endpoint code as the canonical in-memory representation of UMP packet formats.

## Risks
UMP bit-field layout and conversion state must match MIDI 2.0 packet encoding; endian, width, or running-status mistakes will silently corrupt MIDI events. Many cross-referenced structures make partial updates risky unless all constructors/parsers are updated together.

## Test/Build Signals
Build coverage is ALSA rawmidi/UMP support. Runtime signals include endpoint creation, function-block enumeration, protocol switching, packet transmit/receive, and MIDI 1.0 conversion round trips.
