# Research: sources/linux/drivers/media/test-drivers/vicodec/codec-fwht.h

## Purpose

This header defines the internal Fast Walsh Hadamard Transform compressed-frame format and the raw encode/decode interface used by vicodec's FWHT implementation.

## Important APIs/Data Structures

- `FWHT_MAGIC1` and `FWHT_MAGIC2` identify compressed-frame headers and allow stream resynchronization.
- `vic_round_dim(dim, div)` rounds luma/chroma dimensions up to FWHT block requirements.
- `struct fwht_cframe_hdr` is the on-stream big-endian compressed-frame header: version, dimensions, flags, color metadata, and compressed payload size.
- `struct fwht_cframe` stores codec working buffers, quantization parameters, RLC data pointer, and encoded size.
- `struct fwht_raw_frame` describes component pointers and chroma/component layout for raw frames.
- `fwht_encode_frame()` and `fwht_decode_frame()` are the exported raw codec entry points.

## Control Flow

- Callers prepare `fwht_raw_frame` descriptors for input, reference, and destination frames.
- Encoding writes run-length-coded macroblock data into `fwht_cframe.rlc_data` and returns frame flags such as P-coded or unencoded planes.
- Decoding consumes `fwht_cframe` plus header flags and reconstructs destination planes using optional reference-frame data.

## Dependencies

- Linux integer types, bit operations, and byte-order definitions.
- V4L2 FWHT flag semantics from users of this header, especially `codec-v4l2-fwht.c`.

## Integration Points

- `codec-fwht.c` implements the functions and uses the structs directly.
- `codec-v4l2-fwht.c` wraps this format in V4L2 pixfmt metadata and fills `fwht_cframe_hdr`.
- `vicodec-core.c` validates and scans the magic header for stateful decode source-change handling.

## Risks

- All multi-byte stream fields are big-endian; callers must convert consistently.
- Frame dimensions and chroma layout must match the raw frame descriptors or decode can read/write wrong component locations.
- Header comments document invariants such as impossible magic bytes in encoded data; changes to RLC encoding must preserve them.

## Test/Build Signals

- Compile signal is clean inclusion by both codec implementation files.
- Runtime signal is successful encode/decode round trips across supported V4L2 pixel formats, including P-frame reference handling and uncompressed-plane fallback.
