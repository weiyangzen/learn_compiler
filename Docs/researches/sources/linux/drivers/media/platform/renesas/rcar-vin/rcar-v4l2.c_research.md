# Research: sources/linux/drivers/media/platform/renesas/rcar-vin/rcar-v4l2.c

## Purpose
This file implements the userspace-facing V4L2 video node behavior for R-Car VIN. It defines supported memory pixel formats, format negotiation, crop/compose selection ioctls, event subscription, file open/release, video-device registration, and subdevice event forwarding.

## Important APIs/data structures
- `rvin_formats[]` lists supported output formats including NV12/NV16, packed YUV, RGB, alpha RGB, RAW8, GREY, and RAW10 variants.
- `rvin_format_from_pixel()` filters formats by SoC model, VIN id, NV12 support, and RAW10 support.
- `rvin_format_align()`, `rvin_format_bytesperline()`, and `rvin_format_sizeimage()` enforce hardware dimensions, stride alignment, and image size.
- `rvin_enum_fmt_vid_cap()`, `rvin_mc_try_fmt_vid_cap()`, `rvin_mc_s_fmt_vid_cap()`, `rvin_g_selection()`, and `rvin_s_selection()` implement key V4L2 ioctls.
- `rvin_open()` and `rvin_release()` manage runtime PM, file handles, and media pipeline PM.
- `rvin_v4l2_register()` and `rvin_v4l2_unregister()` publish and remove `/dev/video*` nodes.

## Control flow
Video registration initializes `video_device` fields, sets default YUYV 800x600 progressive SRGB format, aligns the format, registers the device, and stores driver data. Userspace format enumeration can be filtered by media bus code; raw bus codes map to matching raw pixel formats, while RGB/YUV bus codes expose the supported memory formats. Setting format is blocked while the vb2 queue is busy, normalizes colorspace fields, aligns dimensions/stride, stores the active format, and resets crop/compose to full frame.

Selection ioctls require a scaler. Crop is clamped inside the upstream subdevice rectangle; compose is clamped inside the output image and adjusted for hardware buffer-address alignment. After selection changes, `rvin_crop_scale_comp()` updates hardware if streaming. Open gets runtime PM, opens a V4L2 file handle, powers the media pipeline, and sets up controls; release uses vb2 cleanup, drops pipeline PM, and runtime-suspends the device. Subdevice notifications are forwarded as V4L2 events to VIN video nodes connected to the notifying subdevice.

## Dependencies
The file depends on V4L2 ioctl/file/event APIs, videobuf2 file helpers, media pad graph helpers, V4L2 subdev `get_fmt`, runtime PM, and shared VIN state plus hardware helpers declared in `rcar-vin.h`.

## Integration points
`rcar-core.c` calls `rvin_v4l2_register()` after async media graph completion and `rvin_v4l2_unregister()` on teardown. `rcar-dma.c` consumes `vin->format`, `vin->crop`, `vin->compose`, and format helper results during stream validation and hardware setup. Upstream source-change or frame-sync events can be delivered to userspace through this file's event subscription and notifier path.

## Risks
Format availability is conditional on both SoC capability and VIN id; enumeration must match stream validation or userspace can select formats that later fail. Crop/compose alignment loops assume the requested rectangle has room to move backward. Selection changes can alter hardware while streaming, so they depend on the DMA-side update functions being safe live. The code forces colorspace defaults rather than honoring userspace-supplied values.

## Test/build signals
Build signals are successful linkage of `rvin_format_from_pixel()`, `rvin_v4l2_register()`, and `rvin_v4l2_unregister()`. Runtime signals include video node registration, correct `VIDIOC_ENUM_FMT` results per bus code and hardware capability, accepted/rejected `S_FMT` while idle/busy, working crop/compose ioctls on scaler-capable VINs, successful open/release PM balancing, and event delivery from connected subdevices.
