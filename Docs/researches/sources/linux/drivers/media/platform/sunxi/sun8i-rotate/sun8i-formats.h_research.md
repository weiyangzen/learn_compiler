# Research: sources/linux/drivers/media/platform/sunxi/sun8i-rotate/sun8i-formats.h

## Purpose
This header declares the rotate driver's pixel-format metadata structure and format helper APIs.

## Important APIs/Data Structures
Important definitions are `ROTATE_FLAG_YUV`, `ROTATE_FLAG_OUTPUT`, `struct rotate_format`, `rotate_find_format`, and `rotate_enum_fmt`. The format metadata stores V4L2 fourcc, hardware format code, plane count, bytes per pixel, subsampling, and flags.

## Control Flow
The header has no executable flow. Runtime format negotiation and hardware programming call the declared helpers implemented in `sun8i_formats.c`.

## Dependencies
It includes `linux/videodev2.h` for fourcc and V4L2 format enumeration types.

## Integration Points
`sun8i_rotate.c` uses this header for output/capture format enumeration, bytesperline/size calculations, and hardware input-format programming.

## Risks
Format flags control whether formats can be destination formats. Incorrect metadata can produce bad pitch, sizeimage, or unsupported hardware programming.

## Test/Build Signals
Compilation validates helper declarations. Runtime validation includes correct `VIDIOC_ENUM_FMT`, `TRY_FMT`, and rotation output layout for multi-plane formats packed into one DMA buffer.
