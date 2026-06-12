# Research: sources/linux/drivers/media/test-drivers/vidtv/vidtv_s302m.h

## Purpose
This header declares the vidtv SMPTE 302M audio encoder interface and the packed elementary-stream structures used by the encoder implementation.

## Important APIs/Data Structures
- `VIDTV_S302M_BUF_SZ` bounds the private encoder buffer.
- `VIDTV_S302M_FORMAT_IDENTIFIER` provides the registration descriptor format identifier for SMPTE 302M private streams.
- `struct vidtv_s302m_ctx` stores encoder-local audio generation state and output buffer pointers.
- `struct vidtv_smpte_s302m_es` represents the SMPTE 302M elementary stream header.
- `struct vidtv_s302m_frame_16` models one 16-bit AES3 sample frame.
- `struct vidtv_s302m_encoder_init_args` carries service ID, sync encoder, and PES header write arguments into initialization.
- Public functions are `vidtv_s302m_encoder_init` and `vidtv_s302m_encoder_destroy`.

## Control Flow
Callers allocate a S302M encoder by filling init arguments and calling `vidtv_s302m_encoder_init`. The returned generic `struct vidtv_encoder` is then driven by the mux/encoder framework until `vidtv_s302m_encoder_destroy` is called.

## Dependencies
The header includes Linux types and references `struct vidtv_encoder` and `struct pes_header_write_args` from vidtv encoder/PES headers. Its packed structures must match the implementation's byte-level serialization.

## Integration Points
This is the public entry point used by vidtv channel construction for adding virtual audio to a transport stream. The format identifier connects to PSI registration descriptors, and the sync encoder pointer connects audio access-unit scheduling to video generation.

## Risks
The context exposes raw buffer fields, making lifecycle ownership important. The fixed buffer size can become a constraint if sample counts or frame packing are changed. The init arguments depend on external PES configuration being valid before the encoder starts.

## Test/Build Signals
Compilation should catch mismatches between the header and encoder implementation. Runtime validation should confirm that a stream using this header emits recognizable SMPTE 302M private audio and that repeated init/destroy cycles do not leak context or buffers.
