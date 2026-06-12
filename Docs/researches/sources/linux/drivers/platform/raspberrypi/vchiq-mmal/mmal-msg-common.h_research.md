# Research: sources/linux/drivers/platform/raspberrypi/vchiq-mmal/mmal-msg-common.h

## Purpose
This header provides common MMAL message status codes and rectangle geometry used by MMAL message format definitions.

## Important APIs/Data Structures
- `enum mmal_msg_status` maps VideoCore MMAL response statuses to names such as success, no memory, invalid argument, not ready, not connected, and bad address.
- `struct mmal_rect` stores signed `x`, `y`, `width`, and `height` fields.

## Control Flow
There is no executable control flow. Consumers decode status values in replies and embed `mmal_rect` inside video crop and geometry structures.

## Dependencies
The header depends on `linux/types.h` for fixed-width signed integer types.

## Integration Points
`mmal-msg-format.h` includes this file for video crop rectangles. MMAL command/reply code uses the status enum when translating firmware responses into kernel errors.

## Risks
Status numeric ordering must match the firmware ABI. Adding or reordering values would break response decoding. Rectangle dimensions are signed, so callers must validate values before converting to unsigned buffer sizes.

## Test/Build Signals
Build signals are successful inclusion by format and message code. Runtime signals are correct translation of MMAL status replies and correct crop rectangle handling during format negotiation.
