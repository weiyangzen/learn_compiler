# Research: sources/linux/drivers/media/platform/st/stm32/stm32-dcmipp/dcmipp-bytecap.c

## Purpose
This file implements the DCMIPP byte capture video node. It exposes a V4L2 capture device at the end of the DCMIPP pipeline, validates capture formats against upstream media-bus codes, manages vb2 DMA-contiguous buffers, programs capture addresses and limits, handles DCMIPP frame/VSYNC/overrun interrupts, and completes captured buffers.

## Important APIs and Data Structures
- `dcmipp_bytecap_pix_map_list[]` maps media-bus codes to V4L2 pixel formats for RGB, YUV, GREY, Bayer, and JPEG.
- `struct dcmipp_buf` wraps a vb2 buffer with prepared DMA address, size, and list node.
- `struct dcmipp_bytecap_device` contains the embedded `video_device`, vb2 queue, media pipeline, upstream subdevice cache, two-buffer hardware state (`active` and `next`), registers, interrupt snapshot, counters, and locks.
- `dcmipp_bytecap_ioctl_ops` exposes format enumeration/try/set/get, frame-size enumeration, and vb2 ioctls.
- `dcmipp_bytecap_qops` implements start/stop streaming and buffer lifecycle.
- Entity ops provide custom `link_validate` to ensure upstream format dimensions and mbus code match the capture pixel format.

## Control Flow
Entity init allocates the capture device, initializes one sink pad, vb2 queue, video-device operations, default format, locks, buffer list, media entity ops, and registers the video device with the parent V4L2 device. Userspace negotiates capture format; `TRY_FMT` clamps dimensions and computes layout, while `S_FMT` rejects busy queues and stores the chosen `v4l2_pix_format`.

Streaming starts by caching the immutable upstream source subdevice, resuming runtime PM, starting the media pipeline, enabling upstream streams, enabling the DCMIPP pipe, selecting the first queued buffer as `next`, programming its address/limit, enabling capture interrupts, and entering RUNNING state. On VSYNC, the shadowed `next` buffer becomes `active`; the driver chooses and programs the next queued buffer or stops capture if not enough buffers remain. On FRAME, it reads captured byte count, completes the active buffer, clips/error-marks oversized frames, and clears active state. Overrun status increments error counters. Stop streaming disables upstream streams and the pipeline, stops capture, waits for capture inactive, disables the pipe, clears interrupts, returns remaining buffers as errors, dumps status, and drops runtime PM.

## Dependencies
The file depends on V4L2 ioctl/media-controller helpers, V4L2 mem-to-pix format helpers, videobuf2 DMA-contig, runtime PM, iopoll, and common DCMIPP register/helper/entity declarations. It relies on the DCMIPP core to request the shared IRQ and dispatch this entity's handler/thread function.

## Integration Points
`dcmipp-core.c` creates this entity as `dcmipp_dump_capture` and links byteproc source pad to its sink pad. `dcmipp-common.h` exposes `dcmipp_bytecap_ent_init()` and release prototypes. The shared IRQ dispatcher calls `dcmipp_bytecap_irq_callback()` and `dcmipp_bytecap_irq_thread()` through the entity device fields.

## Risks
The two-buffer active/next model depends on VSYNC and FRAME ordering; framerate adjustment and overruns require careful recycling to avoid completing the wrong buffer. `link_validate` must match both dimensions and mbus code, so userspace must coordinate subdev and video-node formats before streaming. If too few buffers are queued, capture is deferred and underrun counters increase. Oversized frames are clipped and returned with an error, which can hide upstream format mismatch until runtime.

## Test and Build Signals
Build requires `CONFIG_VIDEO_STM32_DCMIPP` and linkage with common/core/entity files. Runtime signals include video-device registration, format enumeration with duplicate pixel formats removed, successful media link validation, stream start with at least `min_queued_buffers` buffers, VSYNC/FRAME counters advancing, sequence numbers increasing, bytesused matching `P0DCCNTR`, and zero or explainable overrun/limit/nactive/underrun counters on streamoff.
