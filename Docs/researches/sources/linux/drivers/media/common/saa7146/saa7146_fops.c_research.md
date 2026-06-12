# Research: sources/linux/drivers/media/common/saa7146/saa7146_fops.c

## Purpose
This file supplies shared V4L2 file operations, resource tracking, DMA buffer queue helpers, VV initialization/release, and video device registration for SAA7146 video/VBI users.

## Important APIs/Data Structures
- `saa7146_res_get()` and `saa7146_res_free()` manage `vv->resources`.
- `saa7146_buffer_queue()`, `saa7146_buffer_finish()`, `saa7146_buffer_next()`, and `saa7146_buffer_timeout()` coordinate active/queued vb2 buffers.
- `saa7146_vv_init()` registers the V4L2 device, controls, defaults, and video/VBI use ops.
- `saa7146_register_device()` initializes a `video_device` and its `vb2_queue`.
- `video_fops` maps open/release/read/write/poll/mmap/ioctl to V4L2 and vb2 helpers.

## Control Flow
VV init registers a `v4l2_device`, creates brightness/contrast/saturation/flip controls, allocates `struct saa7146_vv`, installs ioctl ops into extension data, writes default BCS and video-port enable registers, runs video and optional VBI init, and stores default formats. Device registration selects video or VBI ioctl ops and queue ops, fills capability masks, initializes the vb2 DMA-SG queue, attaches driver data, and registers the device node. Buffer queueing immediately activates a buffer if none is current, otherwise appends it; IRQ completion finishes current and starts the next buffer or stops hardware.

## Dependencies
- V4L2 device, control, file-handle, and video-device APIs.
- vb2 core and `vb2_dma_sg_memops`.
- SAA7146 video/VBI use ops and queue ops from sibling files.
- Hardware register helpers from the core module.

## Integration Points
Board extensions call `saa7146_vv_init()` during attach, register video/VBI nodes with `saa7146_register_device()`, and release them during detach. IRQ dispatch from `saa7146_core.c` calls `vv_callback()`.

## Risks
- `saa7146_res_get()` has duplicated resource checks, making intent unclear though it still sets bits.
- Buffer state transitions require `dev->slock`; callers assert or take it before queue manipulation.
- VBI write is delegated to extension code only for VBI devices.
- `q->min_queued_buffers = 2` affects streaming startup expectations.

## Test/Build Signals
- Build signal: requires both SAA7146 core exports and V4L2/vb2 APIs.
- Runtime signal: device registration logs the V4L2 node name.
- Streaming signal: buffer timeout should complete the current buffer with error and stop rather than restart capture.
