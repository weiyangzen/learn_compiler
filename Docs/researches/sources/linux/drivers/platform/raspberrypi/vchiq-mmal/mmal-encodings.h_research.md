# Research: sources/linux/drivers/platform/raspberrypi/vchiq-mmal/mmal-encodings.h

## Purpose
This header defines MMAL FourCC constants for compressed video, image, raw pixel, opaque/EGL, audio, H.264 variant, and color-space encodings.

## Important APIs/Data Structures
- `MMAL_ENCODING_*` macros name VideoCore elementary stream encodings such as H.264, MJPEG, I420, NV12, ARGB, SAND, opaque, and EGL image.
- `MMAL_ENCODING_VARIANT_H264_*` macros describe H.264 stream container variants.
- `MMAL_COLOR_SPACE_*` macros name common color-space identifiers.

## Control Flow
The header has no runtime control flow. Consumers compare and assign these constants when configuring MMAL ports and translating between kernel media formats and VideoCore encodings.

## Dependencies
It depends on `MMAL_FOURCC()` being defined by an including header such as `mmal-common.h`.

## Integration Points
MMAL format and port message structures use these encodings in `encoding`, `encoding_variant`, and `color_space` fields. V4L2 bridge code uses the constants when mapping requested pixel formats to VideoCore capabilities.

## Risks
FourCC byte order is encoded directly by `MMAL_FOURCC()`, so misuse without the common header or wrong character constants breaks protocol compatibility. The list is not exhaustive; unsupported or firmware-specific formats may require additional constants.

## Test/Build Signals
Build signals include successful inclusion after `MMAL_FOURCC()` is available. Runtime signals are correct VideoCore format negotiation for representative compressed, raw, opaque, and color-space settings.
