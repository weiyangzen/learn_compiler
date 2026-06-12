# Research: sources/linux/drivers/usb/gadget/function/uvc_queue.h

## Purpose
This header declares the UVC gadget buffer queue abstraction shared between the V4L2 file interface and the USB video transport. It wraps videobuf2 state with UVC-specific per-buffer metadata and an IRQ-protected ready list.

## Important APIs and Data Structures
Important definitions include `UVC_MAX_FRAME_SIZE`, `UVC_MAX_VIDEO_BUFFERS`, `enum uvc_buffer_state`, `struct uvc_buffer`, and `struct uvc_video_queue`. Queue flags are `UVC_QUEUE_DISCONNECTED` and `UVC_QUEUE_DROP_INCOMPLETE`. Declared APIs cover initialization, buffer allocation/query/queue/dequeue, polling, mmap, no-MMU unmapped-area lookup, cancellation, stream enable, buffer completion, and ready-list head lookup.

## Control Flow
The header exposes `uvc_queue_streaming()` as a thin wrapper over `vb2_is_streaming()`. The declared functions are used in a lifecycle where V4L2 allocates and queues buffers, USB code pulls the current head buffer, and completion returns buffers to vb2 with either done or error state.

## Dependencies
It depends on kernel lists, polling, spinlocks, and `videobuf2-v4l2`. It forward-declares `struct file` and `struct mutex` to avoid pulling in heavier headers.

## Integration Points
`uvc_queue.c` implements the declarations. `uvc_v4l2.c` calls the userspace-facing queue functions. `uvc_video.c` reads and updates `struct uvc_buffer` fields such as `mem`, `sg`, `offset`, `bytesused`, and `req_payload_size` while encoding USB requests.

## Risks
`struct uvc_buffer` contains both linear and scatter-gather memory members, so packetization code must respect `queue->use_sg`. `queue->buf_used` tracks partial progress through the head buffer and is shared with encoding paths under `irqlock`. The state enum is advisory unless callers consistently set and complete buffers.

## Test and Build Signals
Compile signals include all UVC gadget function files agreeing on structure layout. Runtime signals include correct V4L2 streaming state, bounded buffer counts, monotonic sequence numbers, and proper error completion on disconnect or missed transfers.
