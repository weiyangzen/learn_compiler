# Research: sources/linux/drivers/usb/gadget/function/uvc_video.c

## Purpose
This file implements USB request allocation, UVC payload header generation, frame packetization, request completion, and streaming enable/disable for the UVC gadget video path.

## Important APIs and Data Structures
The public APIs are `uvcg_video_enable()`, `uvcg_video_disable()`, and `uvcg_video_init()`. Key internal functions include `uvc_video_encode_header()`, `uvc_video_encode_bulk()`, `uvc_video_encode_isoc()`, `uvc_video_encode_isoc_sg()`, `uvcg_video_usb_req_queue()`, `uvc_video_complete()`, `uvcg_video_hw_submit()`, `uvc_video_alloc_requests()`, and `uvcg_video_pump()`. It operates on `struct uvc_video`, `struct uvc_request`, `struct usb_request`, and queue buffers from `uvc_queue.h`.

## Control Flow
Initialization sets default YUYV 320x240 parameters, creates a high-priority workqueue, starts a kthread worker, and initializes the vb2 queue. Enabling streaming starts the queue, computes request size/count from endpoint type, allocates `uvc_request` objects, selects bulk or isochronous encoding, and starts the pump and hardware-submit workers. The pump worker pulls free USB requests and queued video buffers, encodes a payload, then either queues bulk requests directly or puts isochronous requests on the ready list. Completion handles status, returns completed video buffers, recycles requests, and wakes both workers. Disabling stops new request use, cancels work, returns in-flight buffers, frees requests, and streamoffs the queue.

## Dependencies
The file depends on USB gadget endpoints and requests, UVC payload header constants, V4L2 timestamps and pixel defaults, scatter-gather helpers, kthread/workqueue APIs, atomic queued counters, and the UVC queue layer.

## Integration Points
`uvc_v4l2.c` calls enable/disable from stream ioctls and event teardown. `uvc_queue.c` provides buffer readiness and completion. `uvc_trace.h` tracepoints record request queue/completion depth. Endpoint selection, `max_payload_size`, `max_req_size`, and speed-specific descriptors are prepared by the surrounding UVC function code.

## Risks
The code has multiple concurrent contexts: V4L2 queue operations, pump workqueue, kthread hardware submission, and USB completion callbacks. Correct locking with `req_lock` and queue `irqlock` is essential. Isochronous SG encoding mutates scatterlist cursor state in each buffer. Error handling sets `UVC_QUEUE_DROP_INCOMPLETE` on missed transfers and must avoid returning partially encoded buffers as good frames. Disable must safely free requests that may complete after `is_enabled` is cleared.

## Test and Build Signals
Build requires USB gadget, UVC, V4L2, workqueue, and tracing support. Runtime signals include host-visible bulk or isochronous video streaming, trace events with changing queued counts, no stuck `DQBUF` after completions, correct behavior when the endpoint is disabled, and clean teardown without leaked requests or buffers.
