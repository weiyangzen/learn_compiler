# Research: sources/linux/include/uapi/linux/v4l2-mediabus.h

## Purpose
`v4l2-mediabus.h` defines the V4L2 media-bus frame format structure and the deprecated media-bus pixel-code enum aliases. It represents image or metadata format as it travels between media-controller pads, such as sensor-to-ISP or bridge-to-receiver links.

## Important APIs/Data Structures
`V4L2_MBUS_FRAMEFMT_SET_CSC` is a format flag for color-space-conversion behavior. `struct v4l2_mbus_framefmt` carries `width`, `height`, media-bus `code`, field order, colorspace, `ycbcr_enc` or `hsv_enc`, quantization, transfer function, flags, and reserved padding. Outside `__KERNEL__`, the deprecated `enum v4l2_mbus_pixelcode` maps `V4L2_MBUS_FMT_*` names to `MEDIA_BUS_FMT_*` definitions through `V4L2_MBUS_FROM_MEDIA_BUS_FMT`.

## Control Flow
There is no executable logic. Runtime negotiation happens through subdev format ioctls: userspace or drivers propose a `v4l2_mbus_framefmt`, the subdevice adjusts unsupported values, and the resulting active or try format defines link behavior.

## Dependencies
The header includes `<linux/media-bus-format.h>` for `MEDIA_BUS_FMT_*` codes, `<linux/types.h>` for fixed-width fields, and `<linux/videodev2.h>` for V4L2 colorimetry and field enums. This makes it a bridge between media-bus-specific format IDs and broader V4L2 pixel/color metadata.

## Integration Points
It is directly embedded in `struct v4l2_subdev_format` from `v4l2-subdev.h`. Media-controller-aware applications use it to configure sensor, bridge, ISP, and decoder pads. The deprecated pixel-code enum preserves source compatibility for applications that have not moved to `MEDIA_BUS_FMT_*`.

## Risks
The union between `ycbcr_enc` and `hsv_enc` requires interpretation based on colorspace/code. Metadata bus codes use zero for several color fields, so tools must not force ordinary image colorimetry on metadata streams. The enum is frozen and deprecated; adding new bus formats here instead of `media-bus-format.h` would violate the source contract.

## Test/Build Signals
Signals include building media-controller applications, enumerating and setting subdev pad formats, validating colorimetry propagation through pipelines, and compatibility builds that still use `V4L2_MBUS_FMT_*` aliases.
