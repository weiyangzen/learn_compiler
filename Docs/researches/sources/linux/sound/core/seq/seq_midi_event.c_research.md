# Research: sources/linux/sound/core/seq/seq_midi_event.c

## Purpose
`seq_midi_event.c` converts between MIDI 1.0 byte streams and ALSA sequencer event structures. It handles running status, system real-time events, SysEx buffering, and expanded controller encodings.

## Important APIs/Data Structures
Public APIs include `snd_midi_event_new()`, `snd_midi_event_free()`, `snd_midi_event_reset_encode()`, `snd_midi_event_reset_decode()`, `snd_midi_event_no_status()`, `snd_midi_event_encode_byte()`, and `snd_midi_event_decode()`. Internal tables `status_event[]` and `extra_event[]` map MIDI statuses to sequencer event types and encode/decode routines.

## Control Flow
Encoding consumes bytes one at a time. Status bytes initialize parser state, data bytes fill the parser buffer, running status is applied when appropriate, and completed messages populate a sequencer event. SysEx emits a variable-length event when an end byte arrives or the parser buffer fills. Decoding finds a matching sequencer type, emits a status byte unless running status allows omission, fills parameter bytes, and delegates control14/RPN/NRPN expansion to extra decoders.

## Dependencies
The file depends on ALSA sequencer event definitions, MIDI constants from `<sound/asoundef.h>`, spinlocks for parser state, and `seq_memory.c` for variable SysEx expansion during decode.

## Integration Points
`seq_midi.c` and `seq_virmidi.c` use this parser for rawmidi-to-sequencer and sequencer-to-rawmidi translation. It is also a general exported helper for sequencer-aware drivers.

## Risks
Parser state is shared per `snd_midi_event`, so callers must avoid using one parser for unrelated streams unless that is intentional. SysEx output depends on the configured buffer size and can split large streams into multiple variable events. Running-status suppression is stateful and can produce invalid output if decode state is not reset after errors or stream boundaries.

## Test/Build Signals
Build requires ALSA sequencer MIDI-event support. Runtime validation should cover channel voice messages, system messages, running status on/off, SysEx truncation/splitting, and extra controller encodings for control14, RPN, and NRPN.
