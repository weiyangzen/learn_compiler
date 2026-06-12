# Research: sources/linux/drivers/media/platform/renesas/rcar-vin/rcar-vin.h

## Purpose
This header defines the shared types, constants, helpers, and cross-file function declarations for the R-Car VIN driver. It is the contract between core probing/media graph code, DMA/hardware code, and V4L2 video-node code.

## Important APIs/data structures
- `HW_BUFFER_NUM`, `HW_BUFFER_MASK`, and `RCAR_VIN_NUM` define hardware slot count, buffer-address alignment, and maximum VIN instances.
- `enum model_id`, `enum rvin_csi_id`, and `enum rvin_isp_id` classify hardware generations and remote CSI/ISP slots.
- `struct rvin_video_format` describes a memory format with fourcc and bytes per pixel.
- `struct rvin_parallel_entity` tracks an async parallel/BT.656 input.
- `struct rvin_group_route` describes CSI receiver route tables and CHSEL values.
- `struct rvin_info` records SoC capabilities, maximum dimensions, route table, optional scaler, and ISP usage.
- `struct rvin_dev` is the per-VIN state object used across all implementation files.
- `struct rvin_group` stores shared media-device, notifier, VIN array, remote slots, and link setup callback.
- Function declarations expose DMA, V4L2, format, scaler, routing, alpha, and stream helpers.

## Control flow
The header has no executable control flow. It structures runtime flow by defining ownership: `rcar-core.c` fills `rvin_dev` and `rvin_group`, `rcar-v4l2.c` owns userspace-facing format/video-node behavior, and `rcar-dma.c` consumes the stored state to program hardware and manage capture buffers.

## Dependencies
It includes Linux `kref` and V4L2/media headers for async connections, controls, video devices, V4L2 devices, fwnode endpoint data, and videobuf2 V4L2 buffers. Consumers also depend on media entities and the platform device model indirectly through contained objects.

## Integration points
Every VIN implementation file includes this header. It is also where cross-file integration is explicit: registration APIs connect probe to DMA/V4L2 setup, scaler and crop helpers connect selection ioctls to hardware programming, and stream helpers connect vb2 operations to media-subdevice pipelines.

## Risks
Changing shared structures has broad blast radius across all three VIN implementation files. Alignment constants must stay in sync with DMA slot address programming. The `RVIN_REMOTES_MAX` calculation ties CSI and ISP remote arrays together; adding new remote ids requires checking array sizing and link setup loops. Fields protected by `lock` and `qlock` must keep their locking discipline.

## Test/build signals
Build signals include all VIN objects compiling against the shared declarations without duplicate or missing symbols. Runtime signals are indirect: correct buffer slot use, valid media group membership, format state matching hardware programming, and no lock or route-state inconsistencies across core/V4L2/DMA paths.
