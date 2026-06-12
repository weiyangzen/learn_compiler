# Research: sources/linux/drivers/media/platform/st/sti/delta/delta-mjpeg.h

## Purpose
This header defines MJPEG header data structures and declares the MJPEG header parser used by the DELTA MJPEG decoder backend.

## Important APIs/data structures
`struct mjpeg_component` records component ID, horizontal/vertical sampling factors, and quantization table index. `struct mjpeg_header` records header length, sample precision, frame width/height, component count, and up to `MJPEG_MAX_COMPONENTS` components. `delta_mjpeg_read_header` parses an access unit into that structure.

## Control flow
There is no executable flow. The caller provides a byte buffer and receives parsed header fields plus a data offset.

## Dependencies
The header includes `delta.h` for `struct delta_ctx` and shared DELTA types. The implementation is `delta-mjpeg-hdr.c`.

## Integration points
`delta-mjpeg-dec.c` stores a `mjpeg_header` in its private context, uses the parser during decode, and converts width/height fields into DELTA streaminfo.

## Risks
`MJPEG_MAX_COMPONENTS` bounds parser output. Codec code must not assume more components can be represented. Parser callers must pass valid buffer pointers and sizes.

## Test/build signals
Build validates prototype and structure visibility. Runtime validation comes from successful MJPEG header parsing and accurate V4L2 streaminfo negotiation for MJPEG input.
