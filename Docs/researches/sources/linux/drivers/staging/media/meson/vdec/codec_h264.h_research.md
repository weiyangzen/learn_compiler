# Research: sources/linux/drivers/staging/media/meson/vdec/codec_h264.h

## Purpose
This header exposes the H.264 codec operations table to the Meson VDEC platform/format code.

## Important APIs/Data Structures
- Include guard `__MESON_VDEC_CODEC_H264_H_` prevents duplicate inclusion.
- It includes `vdec.h` for `struct amvdec_codec_ops`.
- `extern struct amvdec_codec_ops codec_h264_ops;` is the sole exported symbol declaration.

## Control Flow
The header has no runtime control flow. It lets other compilation units reference the H.264 operation table defined in `codec_h264.c`.

## Dependencies
It depends on the shared decoder core header for the codec-ops type. Users must link with `codec_h264.o` through the Meson VDEC Makefile.

## Integration Points
Platform format tables can assign `.codec_ops = &codec_h264_ops` for H.264 output formats and firmware paths.

## Risks
If the declaration drifts from the definition or the object is omitted from the Makefile, link-time failures occur. Because only the ops object is exported, all H.264 internals remain private to the C file.

## Test/Build Signals
Successful aggregate linking of `meson-vdec` with H.264 format support confirms this header and object declaration are consistent.
