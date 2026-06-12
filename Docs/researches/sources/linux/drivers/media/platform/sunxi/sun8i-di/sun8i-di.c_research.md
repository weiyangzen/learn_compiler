# Research: sources/linux/drivers/media/platform/sunxi/sun8i-di/sun8i-di.c

## Purpose
This file implements the Allwinner sun8i deinterlacer/scaler as a V4L2 memory-to-memory driver. It accepts interlaced NV12/NV21 output-queue buffers and produces progressive capture-queue buffers.

## Important APIs/Data Structures
Important data includes the `deinterlace_formats` NV12/NV21 list, `struct deinterlace_ctx`, and `struct deinterlace_dev`. APIs include V4L2 mem2mem scheduling, vb2 DMA-contig, V4L2 ioctl/file ops, runtime PM, DMA coherent allocation for flag buffers, IRQ completion, and MMIO register helpers.

## Control Flow
Open creates a per-file context with default output and capture formats and a mem2mem context. Streaming output resumes the hardware and allocates two flag buffers. The mem2mem scheduler calls `deinterlace_device_run`, which programs input, previous-frame, output, scaling, coefficients, field count, interrupts, and writeback start. The IRQ completes a destination buffer, toggles fields, may run the second field immediately, and eventually completes the source buffer and previous buffer before finishing the job.

## Dependencies
It depends on register definitions and state types in `sun8i-di.h`, contiguous DMA buffers, platform IRQ/MMIO, `bus`, `mod`, and `ram` clocks, reset control, and runtime PM.

## Integration Points
The driver integrates with userspace through V4L2 mem2mem ioctls and standard vb2 queue operations. Runtime PM initializes the deinterlace hardware and clocks only while output streaming is active.

## Risks
`deinterlace_job_ready` requires one source and two destination buffers, which userspace must satisfy. The previous-buffer handling delays source completion, so stop/error paths must return `ctx->prev`. Coefficient programming uses a short poll timeout and neutral coefficients, so scaler quality and timeout behavior are practical risks.

## Test/Build Signals
Runtime signals include `/dev/video0`-style registration, successful `VIDIOC_STREAMON` on both queues, writeback IRQ completion, correct two-field output sequencing, and no leaked coherent flag buffers. Build signals include V4L2 mem2mem and vb2 DMA-contig linkage.
