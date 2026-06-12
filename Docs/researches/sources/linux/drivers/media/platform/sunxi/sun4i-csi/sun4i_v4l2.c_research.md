# Research: sources/linux/drivers/media/platform/sunxi/sun4i-csi/sun4i_v4l2.c

## Purpose
This file exposes the sun4i CSI V4L2 video node and local bridge subdevice operations, including format negotiation, file operations, and video-device registration.

## Important APIs/Data Structures
The important table is `sun4i_csi_formats`, currently describing one YUYV media-bus input to YUV420M multi-planar capture format. It defines `v4l2_ioctl_ops`, `v4l2_file_operations`, subdev pad ops, and internal subdev ops.

## Control Flow
Userspace queries capabilities and formats, sets or gets the multi-planar capture format, then uses standard vb2 ioctls. Open resumes runtime PM, gets media-pipeline PM, and opens the V4L2 file handle; release drops vb2/file, pipeline PM, and runtime PM. Subdev format ops maintain sink/source pad format state and enumerate supported media bus codes.

## Dependencies
It depends on `sun4i_csi.h`, vb2 ioctl helpers, V4L2 media-controller helpers, runtime PM, and the DMA queue initialized by `sun4i_dma.c`.

## Integration Points
`sun4i_csi_v4l2_register` is called after async notifier completion in `sun4i_csi.c`. It binds the video device to `csi->queue`, sets default format state, and registers a `/dev/video*` node that the DMA streaming code later services.

## Risks
Format support is intentionally narrow; unsupported requests silently fall back to the first format. `s_fmt` does not check `vb2_is_busy`, so format changes while buffers exist would rely on outer locking and userspace ordering. The subdev setter allows arbitrary media-bus code on sink without checking against the table.

## Test/Build Signals
Build signals are successful exported subdev ops and `sun4i_csi_find_format`. Runtime signals include correct `VIDIOC_ENUM_FMT`, `TRY/S/G_FMT`, `/dev/video*` registration, open/close PM balancing, and valid media-ctl pad format reporting.
