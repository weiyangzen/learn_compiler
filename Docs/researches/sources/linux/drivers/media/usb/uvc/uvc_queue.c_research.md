# Research: sources/linux/drivers/media/usb/uvc/uvc_queue.c

## Purpose
This file implements UVC videobuf2 queue management for video capture/output and metadata capture. It bridges vb2 operations with the driver's interrupt-context buffer queue and provides helpers for streaming code to get, complete, requeue, and cancel buffers.

## Important APIs/data structures
`struct uvc_video_queue` owns the vb2 queue, mutex, IRQ spinlock, internal `irqqueue`, stream pointer, flags, and buffer accounting. `struct uvc_buffer` wraps `vb2_v4l2_buffer`, queue list node, kref, state, error flag, memory pointer, length, and bytes used. Public functions are `uvc_queue_init()`, `uvc_queue_cancel()`, `uvc_queue_get_current_buffer()`, `uvc_queue_buffer_release()`, and `uvc_queue_next_buffer()`.

## Control flow
`uvc_queue_init()` configures a vmalloc vb2 queue for video or metadata, selects the appropriate vb2 ops, initializes locks, and prepares the IRQ queue. `uvc_queue_setup()` chooses buffer size from metadata buffer size or current streaming control `dwMaxVideoFrameSize`. `uvc_buffer_prepare()` validates output payloads, rejects disconnected queues, and initializes per-buffer memory and byte counters. `uvc_buffer_queue()` puts buffers on the IRQ queue under spinlock or returns them with error after disconnect. Video start gets a runtime PM reference, resets accounting, and calls `uvc_video_start_streaming()`; video stop stops streaming, drops PM, and returns buffers as errors. Metadata stop only returns metadata buffers because metadata relies on active video streaming. Completion removes buffers from `irqqueue`, uses kref release to handle async users, requeues erroneous buffers when `uvc_no_drop_param` requests no-drop behavior, and finally calls `vb2_buffer_done()`.

## Dependencies
The file depends on videobuf2 V4L2/vmalloc APIs, Linux locking/kref/list helpers, runtime PM helpers exposed as `uvc_pm_get()`/`uvc_pm_put()`, and UVC streaming functions from `uvcvideo.h`.

## Integration points
`uvc_driver.c` registers video and metadata devices through queues initialized here. UVC video decoders call `uvc_queue_get_current_buffer()` and `uvc_queue_next_buffer()` while processing URBs. Disconnect and stream-stop paths call `uvc_queue_cancel()` to return pending buffers and block future queueing.

## Risks
The queue has two synchronization domains: vb2 mutex serialization and IRQ spinlock protection for the internal queue. Disconnect must set `UVC_QUEUE_DISCONNECTED` under the spinlock to avoid races with QBUF. Kref completion means buffers can outlive removal from the IRQ queue while async work still references them. The no-drop parameter changes error behavior by requeueing buffers, which can hide transient frame errors but risks repeated recycling under persistent corruption.

## Test/build signals
Build signals include successful compilation with vb2 vmalloc and UVC video helpers. Runtime signals include successful REQBUFS/QBUF/STREAMON/STREAMOFF for video and metadata queues, correct buffer sizes for selected formats, clean `-ENODEV` after disconnect, PM reference balance around streaming, and no stuck buffers after stop or cancel.
