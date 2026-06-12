# Research: sources/linux/drivers/media/platform/xilinx/xilinx-dma.c

## Purpose
This file implements V4L2 video nodes backed by DMA engine channels for Xilinx Video IP pipelines. It handles vb2 buffer queuing, interleaved DMA setup, format negotiation, media-pipeline validation, and coordinated subdevice streaming.

## Important APIs/data structures
`struct xvip_dma_buffer` wraps a `vb2_v4l2_buffer`, queue link, and owning DMA. Important functions include `xvip_dma_remote_subdev`, `xvip_dma_verify_format`, `xvip_pipeline_start_stop`, `xvip_pipeline_set_stream`, `xvip_pipeline_validate`, vb2 queue callbacks, V4L2 ioctl callbacks, `xvip_dma_init`, and `xvip_dma_cleanup`.

## Control flow
Buffers are queued by preparing an interleaved DMA transfer, filling source or destination fields depending on capture/output, linking the buffer, submitting the descriptor, and issuing pending work if streaming. Start streaming begins a media pipeline, verifies remote subdevice format against the DMA format, prepares shared pipeline state, starts DMA, then starts upstream subdevices when all pipeline DMAs are active. Stop streaming stops pipeline entities, terminates DMA, cleans pipeline state, stops the media pipeline, and returns queued buffers with error.

## Dependencies
The code depends on DMA engine interleaved transfers, Xilinx DMA device alignment, videobuf2 DMA-contig memory, V4L2 file/ioctl helpers, media pipelines, and Xilinx VIP format helpers.

## Integration points
`xilinx-vipp.c` creates DMA nodes from composite graph ports. Remote V4L2 subdevices must expose matching active media-bus formats. Userspace interacts through video-device ioctls and vb2 streaming APIs.

## Risks
Pipeline validation requires exactly one output DMA and at most one input DMA; unsupported graph shapes fail with `-EPIPE`. Format mismatch with the remote subdevice prevents streaming. If descriptor preparation fails, buffers complete with error. The code deliberately omits read/write io modes, so tests must use streaming APIs rather than `cat` style access.

## Test/build signals
Build requires `VIDEOBUF2_DMA_CONTIG` and DMA engine APIs selected by Kconfig. Runtime validation includes registered video nodes, successful `VIDIOC_S_FMT`, queued buffers completing with sequence/timestamp/payload, and stream-on failing cleanly for mismatched graph formats.
