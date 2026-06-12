# Research: sources/linux/sound/core/ump_convert.c

## Purpose

`ump_convert.c` contains conversion helpers between Universal MIDI Packet messages and legacy MIDI 1.0 byte streams. It is used by UMP legacy rawmidi compatibility to translate device UMP input to MIDI bytes and MIDI bytes from legacy clients into MIDI 1.0 or MIDI 2.0 UMP packets.

## Important APIs/Data Structures

- `snd_ump_convert_from_ump()` converts one complete UMP packet to legacy MIDI bytes and returns the target group.
- `snd_ump_convert_to_ump()` feeds one MIDI byte into an `struct ump_cvt_to_ump` context and records a completed UMP packet in `cvt->ump` and `cvt->ump_bytes`.
- `struct ump_cvt_to_ump` keeps parser state for MIDI commands, SysEx fragments, generated UMP bytes, and per-channel bank/RPN tracking.
- `struct ump_cvt_to_ump_bank` tracks RPN, NRPN, data-entry, and bank-select controller state for MIDI 2.0 conversion.
- Helper conversions scale MIDI 2.0 16/32-bit values down to 7/14-bit legacy values and upscale 7/14-bit legacy values to MIDI 2.0 encodings.

## Control Flow

UMP-to-legacy conversion inspects the UMP message type. System messages, MIDI 1.0 channel voice, MIDI 2.0 channel voice, and 7-bit SysEx data messages are converted into byte sequences. MIDI 2.0 conversion downscales velocities, controllers, pressures, pitch bend, and RPN/NRPN values. Program changes with valid bank information expand into bank-select controller bytes plus program change.

Legacy-to-UMP conversion is byte-stream based. `do_convert_to_ump()` recognizes SysEx start/end, realtime/system messages, channel status bytes, data bytes, and incomplete command state. SysEx payload is emitted in up to six-byte UMP data packets. System messages are emitted when all required bytes arrive. Channel voice messages are either packed as MIDI 1.0 UMP or expanded into MIDI 2.0 UMP based on the selected protocol.

For MIDI 2.0 output, controller sequences receive special handling. Bank select is cached until program change, RPN/NRPN selection and data-entry bytes are accumulated into MIDI 2.0 RPN/NRPN messages, and note-on with zero velocity is normalized to note-off.

## Dependencies

- Depends on `<sound/ump.h>` and `<sound/ump_convert.h>` for message field unions, parser state structures, constants, and composition helpers.
- Uses ALSA UAPI constants from `<sound/asound.h>`.
- Exported symbols are GPL-only and consumed by UMP core legacy rawmidi support.

## Integration Points

- `ump.c` calls `snd_ump_convert_from_ump()` for legacy rawmidi input delivery.
- `ump.c` calls `snd_ump_convert_to_ump()` while draining legacy rawmidi output substreams.
- The selected endpoint protocol determines whether MIDI bytes are packed as MIDI 1.0 UMP or upgraded to MIDI 2.0 UMP.
- Per-group converter contexts preserve SysEx, bank, and RPN state across rawmidi byte reads.

## Risks

- The converter is intentionally lossy when downgrading MIDI 2.0 precision to MIDI 1.0 7/14-bit values.
- Incomplete or malformed byte streams are skipped or reset, especially around SysEx and unsupported system commands.
- RPN/NRPN state depends on ordered controller sequences; partial sequences are buffered until enough data is available or flushed by another selection.
- Generated packet sizes can exceed the caller buffer if the caller does not respect `cvt->ump_bytes`; `ump.c` checks this before copying.
- Unsupported UMP message types return zero bytes, so callers must tolerate silent drops.

## Test/Build Signals

- Build validation needs `CONFIG_SND_UMP` users and the public `ump_convert.h` definitions.
- Conversion tests should cover system common/realtime, note on/off, controller, pressure, pitch bend, program change with bank select, RPN/NRPN, and SysEx single/start/continue/end cases.
- Round-trip tests should account for expected precision loss and MIDI 2.0-to-MIDI 1.0 semantic expansion.
- Fuzz-style byte-stream tests should verify that malformed or partial MIDI streams do not overrun converter buffers or emit invalid packet sizes.
