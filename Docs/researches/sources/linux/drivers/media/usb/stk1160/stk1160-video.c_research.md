# Research: sources/linux/drivers/media/usb/stk1160/stk1160-video.c

## Purpose
Isochronous USB video data path for STK1160. It allocates URBs, submits/cancels capture transfers, parses received isochronous packets, copies video bytes into vb2 buffers, and completes frames.

## Important APIs/Data Structures
- `stk1160_next_buffer`, `stk1160_buffer_done`, and `stk1160_copy_video` manage active vb2 buffer filling.
- `stk1160_process_isoc` parses URB packet descriptors and dispatches payload bytes.
- `stk1160_isoc_irq` is the URB completion callback and resubmission point.
- `stk1160_alloc_isoc`, `stk1160_free_isoc`, `stk1160_cancel_isoc`, and `stk1160_uninit_isoc` manage URB lifecycle.
- `struct stk1160_urb` and `struct stk1160_isoc_ctl` are declared in `stk1160.h` and populated here.

## Control Flow
Streaming setup allocates multiple isochronous URBs sized from the selected alternate setting, fills packet descriptors, and submits them. Completion callbacks process packet status/length, copy valid payload into the current buffer, mark frames done on frame boundaries, and resubmit while streaming. Stop/cancel paths kill URBs, free transfer buffers, and reset isochronous control state.

## Dependencies
Depends on Linux USB isochronous APIs, ratelimited logging, vb2 buffer state from `stk1160.h`, and core-selected endpoint/packet-size data.

## Integration Points
Called by `stk1160-v4l.c` start/stop streaming and feeds buffers queued by the vb2 operations. It uses device dimensions and bytes-per-line set by the V4L2 format path.

## Risks
Packet parser mistakes can shift frame alignment or overrun the destination buffer; `stk1160_copy_video` must respect `bytesused` and buffer length. URB resubmission during shutdown is race-prone if the device is disconnected or streaming flags change mid-callback.

## Test/Build Signals
Runtime signals include stable frame delivery under mmap/read streaming, no ratelimited packet-status floods, correct frame sizes for PAL/NTSC, and clean `streamoff`/disconnect without leaked URBs or buffers.
