# Research: sources/linux/drivers/usb/gadget/function/uvc_v4l2.c

## Purpose
This file implements the V4L2 userspace interface for the UVC gadget function. It exposes a video-output device that userspace uses to negotiate format, allocate buffers, stream frames, and respond to UVC control events from the USB host.

## Important APIs and Data Structures
The exported objects are `uvc_v4l2_ioctl_ops` and `uvc_v4l2_fops`. Important helpers include `to_uvc_format()`, format/frame lookup helpers, `uvc_send_response()`, `uvc_v4l2_streamon()`, `uvc_v4l2_streamoff()`, and event subscribe/unsubscribe handlers. It uses `struct uvc_device`, `struct uvc_video`, `struct uvcg_format`, `struct uvcg_frame`, `struct v4l2_format`, `struct v4l2_streamparm`, and `struct uvc_file_handle`.

## Control Flow
Format ioctls map configfs-created UVC formats and frames into V4L2 pixel formats, sizes, and frame intervals. Buffer ioctls delegate to `uvc_queue.c`. `STREAMON` enables the USB video path with `uvcg_video_enable()`, completes a pending UVC setup continuation, and marks the device streaming. `STREAMOFF`, file release, or UVC event unsubscribe disables video, frees buffers, disconnects the UVC function, and wakes waiters. `UVCIOC_SEND_RESPONSE` copies userspace response data into the ep0 control request or stalls ep0 for negative lengths.

## Dependencies
The file depends on V4L2 device, ioctl, event, and file-handle APIs; configfs UVC format structures; UVC gadget core functions from `f_uvc.h`/`uvc.h`; queue and video helpers; and USB ep0 request handling.

## Integration Points
`uvc_video.c` handles actual USB request allocation and packetization after `STREAMON`. `uvc_queue.c` handles buffer lifecycle. `uvc_configfs.c` supplies the format/frame lists that enumeration and try-format logic walk. UVC setup/event delivery is integrated through `uvc_function_connect()`, `uvc_function_disconnect()`, and `uvc_function_setup_continue()`.

## Risks
Only V4L2 output paths are implemented; wrong buffer types return `-EINVAL`. `uvc_v4l2_set_format()` computes `bpp` using the previous `video->width` before assigning the new width, which is a detail to inspect if format changes behave unexpectedly. Event subscription enforces a single UVC application handle for setup events, so competing applications get `-EBUSY`. Userspace must answer setup requests and queue buffers in the expected order or streaming setup remains incomplete.

## Test and Build Signals
Build coverage requires V4L2, UVC gadget, and configfs support. Runtime signals include correct `VIDIOC_QUERYCAP`, format/frame/interval enumeration matching configfs, successful `REQBUFS/QBUF/STREAMON`, host-visible streaming after setup continuation, and clean disable on event unsubscribe or file close.
