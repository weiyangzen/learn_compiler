# Research: sources/linux/include/uapi/linux/v4l2-subdev.h

## Purpose
`v4l2-subdev.h` defines the userspace ioctl ABI for V4L2 sub-device nodes. It lets media-controller applications query capabilities, enumerate pad formats, configure active or try formats, crop and select rectangles, manage frame intervals, exchange routing tables, set client capabilities, and access compatible standard/EDID/DV timing operations.

## Important APIs/Data Structures
`enum v4l2_subdev_format_whence` distinguishes `V4L2_SUBDEV_FORMAT_TRY` from `V4L2_SUBDEV_FORMAT_ACTIVE`. Core structures include `v4l2_subdev_format`, `v4l2_subdev_crop`, `v4l2_subdev_mbus_code_enum`, `v4l2_subdev_frame_size_enum`, `v4l2_subdev_frame_interval`, `v4l2_subdev_frame_interval_enum`, `v4l2_subdev_selection`, and `v4l2_subdev_capability`. Routing support uses `v4l2_subdev_route` and `v4l2_subdev_routing`, with `V4L2_SUBDEV_ROUTE_FL_ACTIVE`. Client opt-ins use `v4l2_subdev_client_capability` and flags such as `V4L2_SUBDEV_CLIENT_CAP_STREAMS` and `V4L2_SUBDEV_CLIENT_CAP_INTERVAL_USES_WHICH`. Ioctls include `VIDIOC_SUBDEV_QUERYCAP`, `G_FMT`, `S_FMT`, frame interval operations, media-bus code/frame-size/frame-interval enumeration, crop/selection operations, routing operations, and client-capability operations.

## Control Flow
Applications generally query capabilities, enumerate pads and codes, try formats with `TRY`, then commit formats, selections, frame intervals, and routes with `ACTIVE`. If stream-aware capability is enabled, `stream` fields participate in ioctl behavior; otherwise the kernel forces stream values to zero. Routing tables are passed through a userspace pointer stored as a 64-bit integer in `v4l2_subdev_routing.routes`.

## Dependencies
The file includes `<linux/const.h>`, `<linux/ioctl.h>`, `<linux/types.h>`, `<linux/v4l2-common.h>`, and `<linux/v4l2-mediabus.h>`. It also refers to V4L2 base types such as `v4l2_rect`, `v4l2_fract`, `v4l2_std_id`, `v4l2_standard`, and DV timing structures from the broader V4L2 UAPI.

## Integration Points
This header is central to media-controller pipelines. It integrates with sensor drivers, bridge chips, decoders, encoders, ISPs, video receivers/transmitters, and userspace tools that configure pad-level topology before streaming through video nodes. Some subdev ioctls mirror `videodev2.h` ioctl payloads for standards, EDID, and DV timings.

## Risks
Risks include incorrect zeroing of reserved arrays, confusing try and active state, ignoring stream fields without setting client capabilities, and mishandling the 64-bit userspace route pointer. The crop API is explicitly obsolete and superseded by selection, so new tooling should prefer selection while preserving crop ABI support.

## Test/Build Signals
Signals include compiling media-controller applications, enumerating subdev formats and frame sizes, setting try and active formats, validating stream-aware routing on devices with `V4L2_SUBDEV_CAP_STREAMS`, and checking ioctl number stability. Tests should cover both legacy non-stream clients and clients that set subdev client capabilities.
