# Research: sources/linux/drivers/usb/gadget/function/f_uvc.c

## Purpose
`f_uvc.c` implements the USB Video Class gadget function. It combines configfs-provided UVC descriptors, USB endpoint setup, V4L2 device registration, EP0 request event forwarding, and streaming altsetting control so a userspace application can act as the camera pipeline.

## Important APIs/data structures
The file operates on `struct uvc_device` from `uvc.h`, especially its embedded `usb_function`, `uvc_video`, descriptor pointers, V4L2 device, video device, state, locks, waitqueue, and control request buffer. Static descriptors provide the IAD, VideoControl interface, optional interrupt status endpoint, VideoStreaming alt 0/1 interfaces, speed-specific isochronous IN endpoints, and SuperSpeed companion descriptors. `uvc_copy_descriptors()` builds per-speed descriptor arrays, including configfs extension units. The function exposes `uvc_function_setup_continue()`, `uvc_function_connect()`, and `uvc_function_disconnect()` to other UVC gadget code.

## Control flow
`uvc_alloc_inst()` creates default camera, processing, and output terminal descriptors and attaches the configfs hierarchy. `uvc_alloc()` resolves streaming headers and descriptor lists from options, initializes `uvc_device`, and returns a deactivated USB function. `uvc_function_bind()` clamps streaming endpoint options, autoconfigures optional interrupt and streaming endpoints, attaches strings, assigns interfaces, copies descriptors for every supported speed, allocates an EP0 control request, registers V4L2 state, initializes video queues, and registers a `/dev/video*` output device. Class-specific EP0 setup requests are queued as `UVC_EVENT_SETUP`; OUT data stages become `UVC_EVENT_DATA` in `uvc_function_ep0_complete()`. `uvc_function_set_alt()` emits connect, streamon, and streamoff events and uses delayed status while userspace responds.

## Dependencies
The file depends on the composite gadget framework, UVC descriptor definitions, V4L2 core/event APIs, configfs helpers in `uvc_configfs.h`, V4L2 operations in `uvc_v4l2.h`, and video queue/endpoint logic in `uvc_video.h`. It uses kernel allocation, mutex, waitqueue, completion, and workqueue facilities.

## Integration points
It registers the `uvc` USB function and a V4L2 video output device. Configfs provides frame/format/header/control descriptor lists, string IDs, extension units, and endpoint tuning. Userspace consumes V4L2 events and replies through UVC gadget ioctls, while `usb_function_activate()` and `usb_function_deactivate()` expose camera connect/disconnect semantics.

## Risks
The function relies on userspace to answer UVC control and stream events; missing userspace responses can hold delayed USB status. Descriptor construction assumes valid configfs descriptor graphs and only rejects missing control/streaming lists. Endpoint parameters are clamped but still may exceed some UDC resource limits. Unbind includes waits for userspace disconnect/release paths, so shutdown behavior depends on V4L2 userspace cooperation. Extension-unit descriptor copying is manual and sensitive to descriptor layout fields.

## Test/build signals
Build coverage should include the UVC gadget and configfs support. Runtime signals are successful configfs linking of streaming headers, descriptor enumeration at FS/HS/SS/SSP, registration of a V4L2 output node with the `function_name` attribute, delivery of `UVC_EVENT_CONNECT`, `UVC_EVENT_SETUP`, `UVC_EVENT_STREAMON`, and `UVC_EVENT_STREAMOFF`, and successful streaming through the selected isochronous IN endpoint.
