# Research: sources/linux/drivers/media/platform/sunxi/sun8i-rotate/sun8i_rotate.c

## Purpose
This file implements the Allwinner DE2 rotate unit as a V4L2 memory-to-memory device with format negotiation, controls, vb2 queues, hardware job programming, interrupt completion, and runtime PM.

## Important APIs/Data Structures
Important functions include `rotate_calc_addr_pitch`, `rotate_device_run`, `rotate_prepare_format`, `rotate_set_cap_format`, `rotate_s_ctrl`, and queue/file/probe helpers. APIs include V4L2 mem2mem, vb2 DMA-contig, V4L2 controls/events, runtime PM, IRQ handling, clocks, resets, and MMIO register access.

## Control Flow
Open allocates a context, initializes default ARGB32 source and matching capture format, creates a mem2mem context, and installs controls. `device_run` takes the next source and destination buffers, programs flip/rotation/burst mode, input format/size/pitches/addresses, destination size/pitches/addresses, enables finish IRQ, and starts hardware. The IRQ clears completion, marks both buffers done, and finishes the mem2mem job.

## Dependencies
It depends on format helpers from `sun8i_formats.c`, register and state definitions from `sun8i-rotate.h`, platform MMIO/IRQ, `bus` and `mod` clocks, reset control, and contiguous DMA buffers.

## Integration Points
Userspace integrates through V4L2 mem2mem ioctls and controls `V4L2_CID_HFLIP`, `V4L2_CID_VFLIP`, and `V4L2_CID_ROTATE`. Runtime PM is tied to output streaming and powers the hardware only while jobs can run.

## Risks
Capture format depends on source format and rotation angle, so changing source format or rotate control checks capture queue busy state. For YUV sources, capture is forced to YUV420. DMA address high registers are written as zero, which assumes usable addresses fit low 32 bits.

## Test/Build Signals
Runtime signals include video-device registration, valid control events, successful one-source/one-destination job completion interrupts, and correct width/height swap for 90/270 degrees. Build signals include successful linkage to format helpers and V4L2 control APIs.
