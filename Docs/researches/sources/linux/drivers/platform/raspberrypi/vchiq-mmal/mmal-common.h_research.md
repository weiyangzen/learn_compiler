# Research: sources/linux/drivers/platform/raspberrypi/vchiq-mmal/mmal-common.h

## Purpose
This header defines common MMAL constants and host-side data structures used by the BCM2835 V4L2/MMAL VCHIQ bridge.

## Important APIs/Data Structures
- `MMAL_FOURCC(a, b, c, d)` constructs MMAL and V4L2-compatible FourCC values.
- `MMAL_MAGIC` identifies MMAL messages.
- `MMAL_TIME_UNKNOWN` represents an unknown timestamp.
- `struct mmal_fmt` maps V4L2 pixel formats to MMAL encodings and component choices.
- `struct mmal_buffer` wraps a `vb2_v4l2_buffer` with MMAL buffer metadata, timestamps, flags, and message context.
- `struct mmal_colourfx` carries color-effect enable and chroma values.

## Control Flow
The header has no executable control flow. It provides structure layouts that MMAL implementation code uses when mapping formats, queueing video buffers, and tracking buffer completion metadata.

## Dependencies
It assumes V4L2/videobuf2, list handling, fixed-width kernel integer types, boolean support, and `BIT_ULL()` are available through including code.

## Integration Points
The MMAL VCHIQ implementation uses these types to bridge V4L2 buffers and VideoCore MMAL messages. `struct mmal_buffer` must keep the V4L2 buffer as its first field for container-style conversions.

## Risks
Format mapping fields must remain consistent with both V4L2 and VideoCore expectations. Timestamp and padding flags affect frame delivery semantics. Because this is a shared internal header, layout changes can ripple through buffer queueing and completion code.

## Test/Build Signals
Build signals are successful inclusion by MMAL implementation files with V4L2 and videobuf2 types visible. Runtime signals come indirectly from correct format negotiation, buffer queue/dequeue behavior, and timestamp propagation.
