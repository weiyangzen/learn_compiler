# Research: sources/linux/drivers/media/platform/samsung/exynos4-is/fimc-isp-video.c

## Purpose
This file implements the V4L2 video-node side of FIMC-IS ISP DMA capture. It exposes the ISP's DMA2 output as a multi-planar capture queue, validates formats and media-pipeline consistency, stages DMA address tables for firmware, and completes buffers from the ISP frame-done interrupt path.

## Important APIs/Data Structures
The main object is `struct fimc_is_video` embedded in `struct fimc_isp` as `video_capture`. Buffers are `struct isp_video_buf`, wrapping `vb2_v4l2_buffer` plus DMA addresses and an ISP-local index. The queue is driven by `isp_video_capture_qops`; file operations use `isp_video_fops`; ioctl handling covers querycap, enum/g/s/try format, reqbufs, streaming, and buffer ioctls. `__get_isp_dma2()` retrieves the firmware parameter block `param_dma_output` for DMA2 output.

## Control Flow
Format setup maps a V4L2 pixel format to an ISP Bayer format and writes DMA output fields. Buffer setup clamps requested buffers to ISP limits, validates plane sizes, and records payload sizes. The first full round of queued buffers writes DMA addresses into the FIMC-IS shared parameter region; only after all requested buffers are staged does it mark buffers prepared and enable streaming. Stream-on starts the media pipeline, validates upstream formats, then calls vb2 stream-on. IRQ completion maps firmware frame numbers to buffer indices, timestamps the buffer, completes it, clears its bit from `buf_mask`, and updates the hardware buffer mask.

## Dependencies
It depends on videobuf2 DMA-contig, V4L2 media-controller helpers, Exynos pipeline callbacks from `media-dev.h`, ISP state and firmware interfaces from `fimc-is.h` and `fimc-is-param.h`, and format lookup from `fimc-isp.c`.

## Integration Points
The video node is registered by the ISP subdev registered callback in `fimc-isp.c`. Runtime PM is acquired on open and released on close. The media graph is opened and closed through `fimc_pipeline_call()`, and stream enable/disable propagates to linked subdevices. DMA buffer addresses are shared with firmware through `is->is_p_region->shared[]` and parameter update calls.

## Risks
`FIMC_ISP_MAX_BUFS` is 4 while request limits allow up to 32, so the local `buffers[]` array is a key safety boundary to audit against actual reqbufs behavior. Stop streaming has a TODO about ensuring DMA really stopped. IRQ buffer indexing assumes nonzero `video->buf_count` and firmware frame numbering alignment. Requeued-buffer detection compares only plane 0 DMA address.

## Test/Build Signals
This file is compiled only when ISP DMA capture support is enabled through `CONFIG_VIDEO_EXYNOS4_ISP_DMA_CAPTURE`. Useful validation is a media-ctl pipeline format match test followed by vb2 capture with at least the minimum two buffers, plus streamoff/reopen coverage and IRQ-driven buffer completion checks.
