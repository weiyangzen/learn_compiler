# Research: sources/linux/drivers/usb/gadget/function/uvc_v4l2.h

## Purpose
This header exposes the UVC gadget V4L2 operation tables to the rest of the UVC function implementation.

## Important APIs and Data Structures
It declares `extern const struct v4l2_ioctl_ops uvc_v4l2_ioctl_ops` and `extern const struct v4l2_file_operations uvc_v4l2_fops`.

## Control Flow
The header has no runtime control flow. Including code installs these operation tables into a `video_device` so V4L2 core can dispatch file operations and ioctls to `uvc_v4l2.c`.

## Dependencies
It relies on V4L2 struct declarations being visible to translation units that include it, and on the definitions in `uvc_v4l2.c`.

## Integration Points
The UVC gadget function's video-device registration code uses these tables to connect the `/dev/video*` node to UVC-specific behavior. Queue, video, and event handling enter through these tables.

## Risks
The header intentionally exposes only operation tables, so all implementation-specific helpers remain private. Any mismatch between declarations and definitions would be caught at build time.

## Test and Build Signals
Build success of the UVC function is the main signal. Runtime validation is that the registered video device dispatches open, mmap, poll, and ioctl operations through the UVC gadget implementation.
