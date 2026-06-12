# Research: sources/linux/drivers/media/test-drivers/vicodec/codec-v4l2-fwht.h

## Purpose

This header defines the V4L2-facing FWHT adapter state and pixel-format metadata used to bridge V4L2 buffers to the raw FWHT codec.

## Important APIs/Data Structures

- `struct v4l2_fwht_pixfmt_info` describes one raw pixel format: FourCC id, bytes-per-line and image-size factors, component steps, chroma subsampling, component/plane counts, and pixel encoding class.
- `struct v4l2_fwht_state` carries current format, visible/coded dimensions, strides, GOP and quantization controls, colorimetry, reference frame, compressed header, compressed scratch buffer, and reference timestamp.
- Format lookup helpers are `v4l2_fwht_find_pixfmt()`, `v4l2_fwht_get_pixfmt()`, `v4l2_fwht_validate_fmt()`, and `v4l2_fwht_find_nth_fmt()`.
- Codec entry points are `v4l2_fwht_encode()` and `v4l2_fwht_decode()`.

## Control Flow

- vicodec configures `v4l2_fwht_state` from queue formats and controls before each job.
- Encoding consumes a raw V4L2 frame, writes a `fwht_cframe_hdr`, and appends compressed FWHT payload.
- Decoding consumes a stored header plus compressed payload and writes a raw V4L2 output frame.

## Dependencies

- Includes `codec-fwht.h` for raw FWHT structures and flags.
- Uses V4L2 pixel-format, colorimetry, and FWHT UAPI types from files that include the proper media headers.

## Integration Points

- `codec-v4l2-fwht.c` implements these declarations.
- `vicodec-core.c` owns `struct v4l2_fwht_state` per file handle and uses the lookup helpers for format enumeration and validation.

## Risks

- `v4l2_fwht_state` combines persistent stream state and per-job header fields; callers must reset it correctly across stream starts, format changes, and resolution changes.
- Pixel-format metadata must remain consistent with raw buffer layout assumptions in `prepare_raw_frame()`.
- Stateless decode reference timestamps are stored here and must correspond to actual capture buffers.

## Test/Build Signals

- Compile signal is successful inclusion by both vicodec core and V4L2 wrapper implementation.
- Runtime signal is correct V4L2 format enumeration and successful FWHT encode/decode for every listed `v4l2_fwht_pixfmt_info`.
