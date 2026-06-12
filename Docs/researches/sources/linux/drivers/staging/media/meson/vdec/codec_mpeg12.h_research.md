# Research: sources/linux/drivers/staging/media/meson/vdec/codec_mpeg12.h

## Purpose
This header exposes the MPEG-1/2 codec operations table for Meson VDEC format registration.

## Important APIs/Data Structures
- Include guard `__MESON_VDEC_CODEC_MPEG12_H_` prevents duplicate inclusion.
- It includes `vdec.h` for the `amvdec_codec_ops` type.
- `extern struct amvdec_codec_ops codec_mpeg12_ops;` is the only declaration.

## Control Flow
There is no runtime control flow. Other files include this header to reference the MPEG-1/2 operations defined in `codec_mpeg12.c`.

## Dependencies
It depends on the shared decoder core header and on the Makefile linking `codec_mpeg12.o` into the Meson VDEC aggregate.

## Integration Points
Platform format tables can bind MPEG-1/2 pixel formats to `codec_mpeg12_ops` and compatible firmware/engine settings.

## Risks
The header is intentionally narrow; drift between declaration, definition, and Makefile object list would surface as link errors.

## Test/Build Signals
Successful `meson-vdec` linking with MPEG-1/2 support validates this header. Runtime coverage is provided through MPEG decode paths using the referenced ops table.
