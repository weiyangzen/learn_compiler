# Research: sources/linux/include/media/v4l2-ioctl.h

## Purpose
`v4l2-ioctl.h` defines the driver callback table for V4L2 ioctl handling plus shared helpers for ioctl dispatch, usercopy, analog TV standard helpers, debug logging, compat translation, and 32-bit time-layout ioctl compatibility.

## Important APIs/Data Structures
`struct v4l2_ioctl_ops` is the central dispatch table. It groups callbacks for query capability, format enumeration/get/set/try across video, VBI, SDR, metadata, and multiplanar types; buffer operations; streaming; standards; input/output; controls; audio; selection/crop; compression; encoder/decoder commands; stream parameters; tuner/frequency; sliced VBI; status logging; advanced debug; frame size/interval enumeration; DV timings; EDID; event subscription; and private default ioctls.

Debug flags include `V4L2_DEV_DEBUG_IOCTL`, `V4L2_DEV_DEBUG_IOCTL_ARG`, `V4L2_DEV_DEBUG_FOP`, `V4L2_DEV_DEBUG_STREAMING`, `V4L2_DEV_DEBUG_POLL`, and `V4L2_DEV_DEBUG_CTRL`. Helper APIs include `v4l2_norm_to_name()`, `v4l2_video_std_frame_period()`, `v4l2_video_std_construct()`, `v4l_video_std_enumstd()`, `v4l_printk_ioctl()`, `video_usercopy()`, and `video_ioctl2()`. Compat structs include `v4l2_event_time32` and `v4l2_buffer_time32`.

## Control Flow
Drivers normally put `video_ioctl2()` in their `v4l2_file_operations.unlocked_ioctl` and fill `video_device.ioctl_ops`. The V4L2 core validates the ioctl, copies userspace arguments through `video_usercopy()`, dispatches to the matching `v4l2_ioctl_ops` callback, and copies results back. Compat helpers translate commands and argument layouts when 32-bit userspace runs on a 64-bit kernel.

## Dependencies
The header depends on Linux poll, fs, mutex, signal, compiler user-pointer annotations, and `linux/videodev2.h`. It forward-declares `v4l2_fh` and `video_device`.

## Integration Points
It integrates directly with `v4l2-dev.h` through `struct video_device.ioctl_ops` and `struct v4l2_file_operations`, with `v4l2-ctrls.h` through control helper callbacks, with `v4l2-event.h` through subscribe/unsubscribe and dequeue event ioctls, with `v4l2-dv-timings.h` for timing-related callbacks, and with memory-to-memory helpers that provide ready-made ioctl implementations.

## Risks
The callback table is broad and type-specific; wiring the wrong single-plane, multiplanar, capture, output, SDR, or metadata callback can expose incorrect behavior. `v4l2_video_std_construct()` is marked obsolete for newer drivers. Private ioctls through `vidioc_default` must preserve priority and validation semantics. Compat paths must handle old time structures correctly.

## Test/Build Signals
Build should cover `CONFIG_COMPAT` and `CONFIG_VIDEO_ADV_DEBUG` variants. Runtime signals include successful `VIDIOC_QUERYCAP`, correct format dispatch by buffer type, buffer and streaming ioctl behavior through vb2 or m2m helpers, expected debug output with `dev_debug`, valid 32-bit compat command translation, and no usercopy faults for ioctl argument structures.
