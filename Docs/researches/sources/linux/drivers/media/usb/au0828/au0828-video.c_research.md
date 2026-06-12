# Research: sources/linux/drivers/media/usb/au0828/au0828-video.c

## Purpose
This file implements AU0828 analog V4L2 video and VBI support, including video-device registration, vb2 queues, isochronous USB capture, input/audio/tuner ioctls, media entities, suspend/resume, and analog stream control.

## Important APIs/data structures
Important functions include `au0828_analog_register()`, `au0828_analog_unregister()`, `au0828_v4l2_device_register()`, `au0828_start_analog_streaming()`, `au0828_stop_vbi_streaming()`, `au0828_isoc_copy()`, `au0828_init_isoc()`, `au0828_uninit_isoc()`, `au0828_s_input()`, and many `vidioc_*` handlers. Data structures used heavily are `struct au0828_dev`, `struct au0828_buffer`, `struct au0828_dmaqueue`, and `struct au0828_usb_isoc_ctl`.

## Control flow
Analog registration switches USB interface 0 to alternate setting 5, discovers the isochronous IN endpoint, initializes queues/timers/default format, creates media entities, initializes vb2, and registers video and VBI nodes. Open enables the analog stream path and resets the bridge. Streaming starts a shared isochronous URB engine and enables subdevice streaming. URB completion calls `au0828_isoc_copy()`, which parses field markers, fills VBI data first, copies interlaced UYVY video, completes buffers, and refreshes timeout timers.

## Dependencies
The file depends on USB isochronous APIs, V4L2 ioctl/event/control/media helpers, videobuf2 vmalloc, AU8522 subdevice operations, tuner core, and AU0828 register access.

## Integration points
`au0828-core.c` calls V4L2 registration, analog registration/unregistration, and suspend/resume hooks. `au0828-vbi.c` supplies VBI queue ops. Board input definitions from `au0828-cards.c` drive routing and audio setup.

## Risks
Video and VBI share one stream engine and reference counter. Isochronous packet parsing depends on device-specific field headers and careful bounds checks. Format support is hardcoded to 720x480 UYVY despite PAL_M being listed. Media-source switching on input changes must coordinate with active media links.

## Test/build signals
Runtime signals include video and VBI device nodes, working `VIDIOC_QUERYCAP`, UYVY capture, VBI capture, input switching, tuner frequency changes, and no buffer starvation under signal loss due to timeout-filled buffers.
