# Research: sources/linux/drivers/staging/media/ipu7/ipu7-isys-subdev.c

## Purpose
This file provides common V4L2 subdevice helpers for IPU7 ISYS bridge entities. It maps media-bus codes to MIPI CSI-2 data types, handles Bayer order conversion after cropping, implements generic stream-aware format/routing operations, and initializes/cleans up subdevice pads and optional controls.

## Important APIs/Data Structures
- `ipu7_isys_mbus_code_to_mipi()` maps supported `MEDIA_BUS_FMT_*` codes to `MIPI_CSI2_DT_*` values.
- `ipu7_isys_is_bayer_format()` identifies raw Bayer data types.
- `ipu7_isys_convert_bayer_order()` flips Bayer order according to odd crop offsets.
- `ipu7_isys_subdev_set_fmt()` clamps formats, selects supported codes, stores sink format, propagates to the routed source pad, and resets crop.
- `ipu7_isys_subdev_set_routing()` validates 1-to-1 routes and applies default stream formats.
- `ipu7_isys_subdev_init()` allocates pads, initializes media entity pads, control handlers, and subdev flags.

## Control Flow
Format setting rejects source-pad changes on multi-pad entities because the bridge does not transcode. Sink-pad format changes are clamped to ISYS min/max dimensions, normalized to a supported code, copied to the opposite routed source stream, and used to reset the source crop rectangle. Routing setup validates the provided routes, forces source streams to zero to avoid source multiplexing, and installs a default 4096x3072 SGRBG10 format. Initialization sets V4L2 stream/event/devnode flags, pad directions, media entity function, internal state init callback, and optional controls.

## Dependencies
The file depends on V4L2 subdev state/routing helpers, media entity APIs, MIPI CSI-2 constants, media-bus format UAPI constants, and local ISYS limits from `ipu7-isys.h`.

## Integration Points
CSI2 receiver initialization calls `ipu7_isys_subdev_init()` and uses the generic format/routing helpers in its pad ops. The video queue path calls `ipu7_isys_get_stream_pad_fmt()` to validate media links and configure firmware pins. `ipu7-isys-video.c` uses `ipu7_isys_mbus_code_to_mipi()` when sensors do not provide frame descriptors.

## Risks
Unsupported media-bus codes trigger a `WARN_ON()` and return `0xff`; callers must reject that before programming firmware. Route normalization to source stream zero simplifies the driver but constrains multiplexing behavior. Crop reset assumes a valid crop object from the opposite route; malformed routing would produce `-EINVAL`.

## Test/Build Signals
Build covers V4L2 routing API compatibility. Runtime signals include successful `VIDIOC_SUBDEV_S_FMT`, route setup, media link validation, correct Bayer order after vertical crop, and firmware pin DT values matching the selected media-bus code.
