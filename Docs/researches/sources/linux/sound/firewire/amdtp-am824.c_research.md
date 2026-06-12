# Research: sources/linux/sound/firewire/amdtp-am824.c

## Purpose

`amdtp-am824.c` implements AM824-format payload handling for IEC 61883-6 AMDTP FireWire audio streams. It configures AM824 stream parameters, maps PCM and MIDI channels into data blocks, converts ALSA S32 PCM samples to/from AM824 quadlets, rate-limits MIDI transmission, and provides protocol callbacks for the generic AMDTP stream engine.

## Important APIs and Data Structures

- `struct amdtp_am824` stores MIDI substream pointers, MIDI FIFO rate-limit state, PCM channel count, MIDI port count, PCM position map, and MIDI data-channel position.
- Exported APIs include `amdtp_am824_set_parameters()`, `amdtp_am824_set_pcm_position()`, `amdtp_am824_set_midi_position()`, `amdtp_am824_add_pcm_hw_constraints()`, `amdtp_am824_midi_trigger()`, and `amdtp_am824_init()`.
- PCM helpers are `write_pcm_s32()`, `read_pcm_s32()`, and `write_pcm_silence()`.
- MIDI helpers are `midi_ratelimit_per_packet()`, `midi_rate_use_one_byte()`, `write_midi_messages()`, and `read_midi_messages()`.
- Stream callbacks are `process_it_ctx_payloads()` for transmit contexts and `process_ir_ctx_payloads()` for receive contexts.

## Control Flow

AM824 initialization chooses the payload-processing callback based on stream direction and calls `amdtp_stream_init()` with AM824 CIP format and protocol-private storage. Parameter setup rejects running streams, validates PCM and MIDI channel limits, translates MIDI ports to MIDI conformant data channels, calls `amdtp_stream_set_parameters()`, sets receive FDF for output streams, initializes PCM channel positions, sets the default MIDI position after PCM channels, and computes MIDI FIFO rate-limit thresholds.

During transmit processing, each packet descriptor's payload is filled with PCM data from the ALSA ring buffer or AM824 silence, then optional MIDI bytes are inserted into MPX-MIDI slots. During receive processing, PCM samples are copied from AM824 quadlets into the ALSA ring buffer and optional MIDI bytes are delivered to active raw MIDI substreams. MIDI trigger simply swaps the active substream pointer for a port with `WRITE_ONCE()`.

## Dependencies

The file depends on the generic AMDTP stream engine, ALSA PCM/rawmidi APIs, AM824 header constants, endian helpers, and kernel allocation/utilities. It uses `amdtp_rate_table[]`, `s->syt_interval`, `s->data_block_quadlets`, packet descriptors, and direction/flag semantics from `amdtp-stream.h`.

## Integration Points

Family-specific FireWire drivers use these APIs when their devices carry AM824 PCM/MIDI data. The file plugs into the generic engine through `process_ctx_payloads`, while ALSA PCM constraints are layered on top of generic AMDTP constraints plus a 24-valid-bits-in-32 constraint.

## Risks

Parameter changes while running are rejected because packet layout is used by active DMA callbacks. PCM position mapping must stay within configured channel counts or samples will be placed in the wrong data block positions. MIDI rate limiting uses an assumed small device FIFO; too conservative a value can throttle MIDI, while too loose a value can overflow device MIDI receivers. The receive path handles `CIP_UNALIGHED_DBC` spelling as defined by stream flags and uses DBC to select MIDI port rotation.

## Test and Build Signals

Build signals include successful export of AM824 APIs from `snd-firewire-lib`. Runtime validation should cover accepted sample rates via `amdtp_stream_set_parameters()`, rejection of too many PCM or MIDI channels, correct S32/24-bit PCM sample placement, silence generation without PCM substream, MIDI transmit/receive on up to eight ports, ALSA constraints showing S32 with 24 meaningful bits, and stable operation when PCM and MIDI are active together.
