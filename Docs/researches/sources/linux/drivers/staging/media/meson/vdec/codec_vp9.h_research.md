# Research: sources/linux/drivers/staging/media/meson/vdec/codec_vp9.h

## Purpose
This header exposes the VP9 codec operations table for Meson VDEC platform format registration.

## Important APIs/Data Structures
- Include guard `__MESON_VDEC_CODEC_VP9_H_` prevents duplicate inclusion.
- It includes `vdec.h` for `struct amvdec_codec_ops`.
- `extern struct amvdec_codec_ops codec_vp9_ops;` declares the operations implemented in `codec_vp9.c`.

## Control Flow
The header has no runtime logic. It makes the VP9 ops table available to platform/format code.

## Dependencies
It depends on the shared decoder core header and on the Makefile linking `codec_vp9.o` into the `meson-vdec` aggregate.

## Integration Points
Platform format tables bind VP9 output formats to `codec_vp9_ops`; the generic VDEC core then invokes that table through the `amvdec_codec_ops` callbacks.

## Risks
The narrow declaration is low risk, but stale declaration/object-list drift would cause link failures or missing VP9 support.

## Test/Build Signals
Successful build/link of `meson-vdec` with VP9 format support confirms this header is consistent. Runtime VP9 decode exercises the referenced operations.
