# Research: sources/linux/sound/firewire/motu/amdtp-motu.c

## Purpose

Implements MOTU-specific AMDTP packet formatting, PCM copy, MIDI byte transport, source packet header timing cache, DSP message parser dispatch, and tracepoint probing.

## Important APIs and Data Structures

Public functions are `amdtp_motu_set_parameters()`, `amdtp_motu_add_pcm_hw_constraints()`, `amdtp_motu_midi_trigger()`, and `amdtp_motu_init()`. Internal `struct amdtp_motu` stores PCM chunk layout, MIDI offsets, MIDI pacing, and an `amdtp_motu_cache` pointer.

## Control Flow

Parameter setup maps sample rate to mode, computes data block quadlets from packet format chunks, and configures the generic stream. Input processing caches SPH event offsets, reads PCM/MIDI, dispatches register-DSP or command-DSP parsers, and emits tracepoints. Output processing writes PCM or silence, sends paced MIDI bytes, and reconstructs SPH timing from the cache.

## Dependencies

Depends on `motu.h`, AMDTP stream/domain APIs, ALSA PCM/rawmidi, MOTU specs/packet formats, DSP parser functions, and `amdtp-motu-trace.h`.

## Integration Points

Used by MOTU stream and MIDI layers to translate between ALSA buffers and the device's 3-byte PCM chunk packet format. The timing cache couples tx and rx streams for SPH generation.

## Risks

Packet layout is spec-dependent; wrong offsets corrupt PCM, MIDI, or DSP messages. Cache head/tail timing must stay synchronized across duplex streams. Protocol v3 and specific models require nonstandard CIP flags.

## Test and Build Signals

Signals include valid stream init for protocol versions, correct 24-bit PCM audio, MIDI pacing near 31.25 kbaud, DSP meter updates, tracepoint output, and stable duplex timing.
