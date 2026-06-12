# Research: sources/linux/drivers/media/test-drivers/vidtv/vidtv_s302m.c

## Purpose
This file implements a virtual SMPTE 302M/AES3 audio encoder for vidtv. It synthesizes a deterministic 16-bit audio tone sequence, packages samples into SMPTE 302M elementary stream frames, wraps them in PES through the generic encoder contract, and synchronizes audio access units with a video encoder when present.

## Important APIs/Data Structures
- `vidtv_s302m_encoder_init` creates a `struct vidtv_encoder` configured for private-stream SMPTE 302M output.
- `vidtv_s302m_encoder_destroy` releases encoder context, access units, encoded buffers, and encoder storage.
- Internal `struct vidtv_s302m_ctx` tracks audio sample counters, note state, buffer, and timing metadata.
- `struct vidtv_smpte_s302m_es` and `struct vidtv_s302m_frame_16` define the private ES frame header and 16-bit AES3 subframe layout.
- The static reverse-bit table, tone-duration score, and sine math helpers generate repeatable sample data.

## Control Flow
Initialization allocates an encoder and context, configures stream IDs and timing values, and installs encode/destroy callbacks. During encode, the file allocates access units, derives sample counts from a synchronized video encoder or defaults, fills the temporary ES buffer with SMPTE 302M headers and AES3 sample frames, updates PTS values, and delegates PES wrapping through the encoder framework. Destroy walks access units and frees allocated context/buffer state.

## Dependencies
The implementation uses kernel allocation, vmalloc, fixed-point arithmetic, CRC/bit manipulation, jiffies helpers, and ratelimited logging. It depends on `vidtv_common.h` for allocation and bit helpers, `vidtv_encoder.h` for the encoder/access-unit contract, and `vidtv_s302m.h` for public structures and constants.

## Integration Points
The encoder plugs into vidtv channel/mux setup as an elementary stream provider. Its PMT metadata is expected to be represented as private data with a registration descriptor, and its PES packets feed the transport mux. Synchronization with a video encoder lets the mux generate aligned audio and video access units.

## Risks
The format is manually packed and bit-reversed, so sample width, byte order, and SMPTE 302M header fields are fragile. Audio/video sync depends on the synchronized encoder's access-unit list and sampling rates. Buffer sizing must account for generated samples and PES overhead. The generated score/tone state is persistent across calls, so reset behavior matters for repeatability.

## Test/Build Signals
Build signals are successful vidtv compilation with the S302M encoder enabled. Runtime signals include PES packets with stable PTS increments, PMT-recognized private audio, playable or decodable SMPTE 302M audio in captured TS output, and absence of allocation leaks when starting/stopping vidtv streams repeatedly.
