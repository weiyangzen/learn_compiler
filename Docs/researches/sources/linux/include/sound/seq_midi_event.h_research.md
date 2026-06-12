# Research: sources/linux/include/sound/seq_midi_event.h

## Purpose
This header declares the MIDI byte-stream to ALSA sequencer event encoder/decoder. It lets raw MIDI streams be translated into structured sequencer events and sequencer events be emitted as MIDI bytes.

## Important APIs and Data Structures
`MAX_MIDI_EVENT_BUF` caps the internal buffer at 256 bytes. `struct snd_midi_event` tracks queued byte count, read position, current event type, running status command, no-status mode, allocated buffer size, buffer pointer, and spinlock. APIs include allocation/free, encode/decode reset, running-status control through `snd_midi_event_no_status()`, byte-by-byte encoding via `snd_midi_event_encode_byte()`, and event-to-byte decoding via `snd_midi_event_decode()`.

## Control Flow
A caller allocates a parser with a chosen buffer size, feeds incoming MIDI bytes one at a time to `snd_midi_event_encode_byte()`, and receives a completed `snd_seq_event` when enough bytes have accumulated. For output, the caller passes a sequencer event to `snd_midi_event_decode()` with an output buffer and maximum count. Reset helpers clear encoder or decoder state.

## Dependencies
The header depends on ALSA sequencer UAPI event structures and Linux spinlocks. It is often used by rawmidi and virtual MIDI code that must preserve MIDI running-status semantics.

## Integration Points
It bridges raw byte-oriented MIDI devices with ALSA sequencer clients and is directly used by `seq_virmidi.h`. It also supports drivers that need sequencer event transport while exposing raw MIDI device files.

## Risks
Buffer size must be sufficient for expected sysex and event payloads. Running-status behavior changes when no-status mode is enabled. Encode/decode state is mutable and protected by the parser lock, so sharing one parser across unrelated streams can mix state.

## Test and Build Signals
Build signals include rawmidi/sequencer bridge users compiling. Runtime signals include correct note/control/sysex conversion, no parser overflow for long messages, proper reset behavior, and accurate byte counts from decoding.
