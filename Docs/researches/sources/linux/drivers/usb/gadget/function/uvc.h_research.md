# Research: sources/linux/drivers/usb/gadget/function/uvc.h

## Purpose
This header defines the core runtime structures, logging macros, constants, and exported control hooks for the USB Video Class gadget driver.

## Important APIs and Data Structures
Trace flags and `uvcg_*` macros provide UVC-specific debugging and gadget-device logging. Constants bound setup request, event, request-header, interrupt, and streaming buffer sizes. `struct uvc_request` wraps a USB request with scatterlist state, payload header, last buffer, and list linkage. `struct uvc_video` owns the streaming endpoint, pump/workqueue/kthread state, queued counter, frame parameters, request lists, encoding callback, payload accounting, V4L2 queue, and frame ID. `enum uvc_state` tracks disconnected, connected, and streaming states. `struct uvc_device` embeds V4L2 and USB function objects, runtime video state, descriptor pointers, interfaces, control request/buffer, interrupt endpoint state, and event state. `struct uvc_file_handle` links V4L2 file handles to the UVC video object.

## Control Flow
The UVC function transitions from disconnected to connected and streaming as USB configuration and video streaming state change. Video pump workers pull buffers from the V4L2 queue, encode UVC payloads into free requests, move them to ready lists, and queue them to the streaming endpoint. Control setup handling can be continued through `uvc_function_setup_continue()`, while `uvc_function_connect()` and `uvc_function_disconnect()` notify userspace-visible state.

## Dependencies
The header depends on Linux list/mutex/spinlock/wait primitives, USB composite declarations, V4L2 core/file-handle/device headers, videodev2 types, and `uvc_queue.h`.

## Integration Points
`f_uvc.c`, `uvc_video.c`, `uvc_v4l2.c`, `uvc_queue.c`, and configfs code share these structures. `u_uvc.h` supplies descriptor configuration that is copied into `uvc_device.desc`.

## Risks
Request-list state is split between free, ready, allocated, and queued counters under locks/workers; races can cause dropped frames or endpoint misuse. Frame parameters are protected by a mutex and must match active descriptors. Control events bridge USB setup and userspace V4L2 handling, so cancellation/disconnect paths need strict state updates.

## Test and Build Signals
Build coverage requires UVC gadget, V4L2, and USB composite support. Runtime validation includes V4L2 device registration, userspace opening with a UVC handle, host probe/commit control handling, streaming start/stop, nonempty video payloads with correct headers, interrupt/control behavior, and clean disconnect/unbind.
