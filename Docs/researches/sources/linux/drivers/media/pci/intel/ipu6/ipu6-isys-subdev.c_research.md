# Research: sources/linux/drivers/media/pci/intel/ipu6/ipu6-isys-subdev.c

## Purpose
This file provides common V4L2 subdevice helpers for IPU6 ISYS bridge-style entities. It centralizes media-bus code conversion, Bayer order adjustment, format propagation, routing setup, pad allocation, and control-handler initialization.

## Important APIs/Data Structures
Exported helpers include `ipu6_isys_mbus_code_to_bpp()`, `ipu6_isys_mbus_code_to_mipi()`, `ipu6_isys_is_bayer_format()`, `ipu6_isys_convert_bayer_order()`, `ipu6_isys_subdev_set_fmt()`, `ipu6_isys_subdev_enum_mbus_code()`, `ipu6_isys_get_src_stream_by_src_pad()`, `ipu6_isys_subdev_set_routing()`, `ipu6_isys_subdev_init()`, and `ipu6_isys_subdev_cleanup()`. The core object is `struct ipu6_isys_subdev`.

## Control Flow
Format setting clamps dimensions to ISYS limits, selects the first supported media-bus code when the requested code is unavailable, stores the format on the addressed pad/stream, and propagates sink formats to the routed source stream. Routing validation accepts only one-to-one routes and initializes a default sink-pad 0 stream 0 to source-pad 1 stream 0 route with a 4096x3072 SGRBG10 format. Initialization sets subdev flags, allocates pads, marks sink pads as must-connect, initializes controls when requested, and registers media entity pads.

## Dependencies
The file depends on media entity APIs, MIPI CSI-2 data type constants, V4L2 subdev stream-aware routing/state helpers, and IPU6 ISYS width/height constants.

## Integration Points
CSI-2 receiver subdevices use these helpers to share routing and format behavior with the ISYS video pipeline. The queue/video validation path calls `ipu6_isys_get_src_stream_by_src_pad()` and the format conversion helpers when building firmware input/output pin configuration.

## Risks
Unsupported bus codes fall back to defaults with warnings, which can hide topology mistakes until stream validation. Bayer order conversion assumes the code exists in a tightly ordered lookup table. Routing is deliberately limited to one-to-one mappings, so multi-route extensions must update this common code carefully.

## Test/Build Signals
Build coverage requires stream-aware V4L2 subdev state APIs. Runtime signals include successful media-ctl format propagation, correct crop reset after sink format changes, and successful link validation between CSI-2 subdevices and capture video nodes.
