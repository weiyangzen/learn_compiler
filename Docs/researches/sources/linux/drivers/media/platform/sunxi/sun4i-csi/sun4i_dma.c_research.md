# Research: sources/linux/drivers/media/platform/sunxi/sun4i-csi/sun4i_dma.c

## Purpose
This file implements the sun4i CSI vb2 DMA capture queue, buffer-slot programming, streaming start/stop, and interrupt handling.

## Important APIs/Data Structures
The local `struct sun4i_csi_buffer` wraps `vb2_v4l2_buffer` with a list node. Important APIs include `vb2_queue_init`, `vb2_dma_contig_plane_dma_addr`, `dma_alloc_coherent`, `video_device_pipeline_alloc_start/stop`, `v4l2_subdev_call(... s_stream ...)`, and `devm_request_irq`.

## Control Flow
Queued buffers enter `csi->buf_list`. `start_streaming` allocates a scratch buffer, starts the media pipeline, programs active dimensions, polarity, format, buffer length, fills both hardware slots, enables double buffering and frame-done interrupts, starts CSI capture, and then starts the upstream subdev. The ISR acknowledges interrupts, checks frame done, marks the completed hardware slot, programs the next queued or scratch buffer, and increments the sequence.

## Dependencies
It depends on format state prepared in `sun4i_v4l2.c`, register definitions and shared state from `sun4i_csi.h`, and the remote sensor subdev discovered in `sun4i_csi.c`.

## Integration Points
`sun4i_csi_dma_register` is called from platform probe and registers the V4L2 device plus IRQ. The vb2 queue is attached to the video device by `sun4i_csi_v4l2_register`. Streaming coordinates with the media pipeline and upstream sensor stream state.

## Risks
The scratch buffer masks underruns but drops frames silently when userspace does not keep enough buffers queued. Buffer slot logic assumes the hardware double-buffer status bit accurately identifies the next slot. Error paths must return queued buffers with the right state and free coherent memory exactly once.

## Test/Build Signals
Build signals include successful references to vb2 DMA-contig APIs and exported registration functions. Runtime signals include clean `STREAMON/STREAMOFF`, frame-done IRQs, monotonic sequence values, and no buffer leaks or stuck capture when userspace drains buffers slowly.
