# Research: sources/linux/drivers/media/platform/rockchip/rkcif/rkcif-common.h

## Purpose
This header defines the shared Rockchip CIF driver model used by DVP, MIPI, interface, stream, and platform driver files. It centralizes enums, buffer state, format descriptors, interface state, stream state, SoC match data, and the top-level device object.

## Important APIs/data structures
Important enums include format type, stream ID, interface index, pad index, interface status/type, MIPI format type, and plane index. `struct rkcif_buffer` wraps a vb2 buffer and DMA addresses; `struct rkcif_dummy_buffer` provides drop space. `struct rkcif_input_fmt` and `struct rkcif_output_fmt` describe media bus and memory formats. `struct rkcif_stream` owns vb2/video-device state and callback hooks. `struct rkcif_interface` owns the bridge subdev, pads, fwnode endpoint data, streams, and crop callback. Match data structs describe DVP/MIPI register layouts and feature flags. `struct rkcif_device` holds platform resources, media/V4L2 devices, notifier, and all interfaces.

## Control flow
No executable flow is implemented here, but the structures define the driver lifecycle: platform probe fills `rkcif_device`, capture modules initialize `rkcif_interface` and `rkcif_stream`, stream code uses callback hooks for hardware-specific queue/start/stop, and interface code propagates V4L2 formats/crops to streams.

## Dependencies
The header includes Linux clock, mutex, regmap, media-controller, V4L2, fwnode, subdev, and vb2 V4L2 headers. It includes `rkcif-regs.h` for register indices embedded in match data.

## Integration points
All listed RKCIF C and H files depend on this header. It is the ABI between hardware-specific DVP/MIPI capture code, generic stream handling, generic interface handling, and the platform driver.

## Risks
Changing fields or enum ordering has wide impact because register tables, array indexing, stream IDs, and media stream routing all rely on stable values. The top-level `interfaces[RKCIF_IF_MAX]` array is indexed directly by DVP/MIPI enum values, so enum changes can corrupt integration.

## Test/build signals
Build signal is broad: every listed RKCIF file includes or depends on this header. Runtime signal comes from probing devices with DVP only and DVP plus MIPI, exercising all shared structures.
