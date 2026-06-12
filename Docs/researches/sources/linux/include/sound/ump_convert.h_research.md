# Research: sources/linux/include/sound/ump_convert.h

## Purpose
Declares state and helpers for converting between legacy MIDI byte streams and Universal MIDI Packets.

## Important APIs/Data Structures
- Structures: `ump_cvt_to_ump_bank`, `ump_cvt_to_ump`.
- Functions/helpers: `snd_ump_convert_from_ump`, `snd_ump_convert_to_ump`, `snd_ump_convert_reset`.
- Key macros/constants include `__SOUND_UMP_CONVERT_H`.

## Control Flow
The conversion context tracks running status, bank/RPN/NRPN state, and pending bytes; callers reset it, feed legacy bytes into `snd_ump_convert_to_ump`, or convert UMP words back into legacy MIDI bytes.

## Dependencies
Direct includes: `<sound/ump_msg.h>`.

## Integration Points
Used by UMP endpoints that expose or consume legacy rawmidi streams alongside MIDI 2.0 packets.

## Risks
UMP bit-field layout and conversion state must match MIDI 2.0 packet encoding; endian, width, or running-status mistakes will silently corrupt MIDI events.

## Test/Build Signals
Build coverage is ALSA rawmidi/UMP support. Runtime signals include endpoint creation, function-block enumeration, protocol switching, packet transmit/receive, and MIDI 1.0 conversion round trips.
