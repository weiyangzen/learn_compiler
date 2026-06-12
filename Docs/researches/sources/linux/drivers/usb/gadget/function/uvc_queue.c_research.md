# Research: sources/linux/drivers/usb/gadget/function/uvc_queue.c

## Purpose
This file implements the videobuf2-backed buffer queue for the UVC gadget video path. It exposes V4L2 buffer operations to userspace while maintaining an IRQ-safe list of buffers ready for USB packetization.

## Important APIs and Data Structures
The main APIs are `uvcg_queue_init()`, `uvcg_alloc_buffers()`, `uvcg_query_buffer()`, `uvcg_queue_buffer()`, `uvcg_dequeue_buffer()`, `uvcg_queue_poll()`, `uvcg_queue_mmap()`, `uvcg_queue_cancel()`, `uvcg_queue_enable()`, `uvcg_complete_buffer()`, and `uvcg_queue_head()`. The file implements `vb2_ops` callbacks `uvc_queue_setup()`, `uvc_buffer_prepare()`, and `uvc_buffer_queue()`. It operates on `struct uvc_video_queue` and per-buffer `struct uvc_buffer`.

## Control Flow
Queue initialization configures vb2 for `MMAP`, `USERPTR`, and `DMABUF`, selects scatter-gather DMA if the gadget supports it, and falls back to vmalloc memory on SG allocation failure. When userspace queues a buffer, vb2 calls `uvc_buffer_prepare()` to validate payload size and cache memory or SG pointers, then `uvc_buffer_queue()` appends it to the IRQ queue. Streaming enable calls `vb2_streamon()` and resets sequence and partial-buffer state. Completion stamps sequence, timestamp, payload size, and returns the buffer to vb2; cancellation marks all pending buffers as errors.

## Dependencies
The file depends on videobuf2 core, `videobuf2-dma-sg`, `videobuf2-vmalloc`, V4L2 buffer types, USB gadget scatter-gather capability, `uvc_video` image sizing, and UVC tracing/logging helpers.

## Integration Points
`uvc_v4l2.c` uses these APIs to implement V4L2 ioctls, mmap, and poll. `uvc_video.c` consumes `uvcg_queue_head()` from its pump worker and calls `uvcg_complete_buffer()` from USB completion handling. Queue state flags such as `UVC_QUEUE_DISCONNECTED` and `UVC_QUEUE_DROP_INCOMPLETE` coordinate disconnect and missed-transfer behavior with the USB side.

## Risks
Locking is split between the vb2 mutex and `irqlock`; incorrect use can race buffer return, disconnect, and queueing. Clearing `UVC_QUEUE_DISCONNECTED` on streamoff is explicitly noted as imperfect because it does not guarantee host reconnection. SG fallback changes memory ops after an allocation failure and must remain compatible with queued-buffer state. Incomplete-frame dropping affects only the next completed buffer and must be coordinated with packetization errors.

## Test and Build Signals
Build coverage requires V4L2 and vb2 memory backends. Runtime signals include successful `REQBUFS`, `QBUF`, `STREAMON`, USB transmission, `DQBUF`, mmap/poll behavior, vmalloc fallback when SG setup fails, and error returns after disconnect.
