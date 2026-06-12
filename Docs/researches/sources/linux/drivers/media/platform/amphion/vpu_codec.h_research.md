# Research: sources/linux/drivers/media/platform/amphion/vpu_codec.h

## Purpose

This header defines codec parameter payloads shared between the V4L2 encoder/decoder front ends and firmware-specific RPC implementations. It is the structured driver-side representation of encode and decode configuration before those settings are packed into firmware tables or command data.

## Important APIs/Data Structures

- `struct vpu_encode_params` stores input/output formats, H.264 profile/tier/level, frame rate, source size/stride, crop, output size, GOP/B-frame settings, rate-control and bitrate limits, QP ranges, SAR fields, and color metadata.
- `struct vpu_decode_params` stores coded format, output pixel format, display delay settings, non-frame-mode flag, submitted frame count, end flag, and user-data buffer base/size.
- Nested `sar` and `color` substructures group related encoder VUI and colorspace metadata.
- Decode `udata` describes a firmware-visible user-data buffer used by decoder sessions.

## Control Flow

- Encoder V4L2 controls and format ioctls update `vpu_encode_params` in `venc.c`.
- Decoder format and control paths update `vpu_decode_params` in `vdec.c`.
- Start paths pass these structures to `vpu_iface_set_encode_params()` or `vpu_iface_set_decode_params()` before `CONFIGURE_CODEC` or `START` commands.
- Runtime changes, such as encoder bitrate changes or decoder drain/end flags, update the same structures and send `VPU_CMD_ID_UPDATE_PARAMETER` or equivalent decode parameter updates.

## Dependencies

- Uses V4L2 scalar types and `struct v4l2_fract`/`struct v4l2_rect`, so it depends on V4L2 headers being included by users.
- Consumed by firmware adapters selected through `vpu_rpc.c`; listed decode implementation is `vpu_malone.c`, while encoder implementation is selected through Windsor hooks.
- Uses fixed-width kernel integer types such as `u32`.

## Integration Points

- `venc.c` is the main producer of `vpu_encode_params`; firmware-specific encoder RPC code is the consumer.
- `vdec.c` is the main producer of `vpu_decode_params`; `vpu_malone_set_decode_params()` consumes it for i.MX8Q decoder cores.
- Command code sends parameter-update commands after the interface layer writes these parameters into shared memory.

## Risks

- These structs are driver-internal contracts, not firmware wire layouts. Firmware adapters must translate fields correctly rather than assuming binary compatibility.
- Fields such as frame count, end flag, display delay, and bitrate-change state are mutable during streaming; stale values can alter drain/latency behavior.
- Colorspace values may be V4L2-facing in front ends and firmware-facing after conversion, depending on adapter handling.

## Test/Build Signals

- Build signal: both encoder and decoder files compile with these definitions and no duplicate local parameter structures.
- Runtime signal: `S_FMT`, `S_PARM`, and V4L2 controls should be reflected in firmware behavior and debugfs output.
- Firmware signal: decode sequence headers and encode output should match configured format, size, rate-control, SAR, and colorspace settings.
