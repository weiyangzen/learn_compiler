# Research: sources/linux/drivers/media/platform/xilinx/xilinx-dma.h

## Purpose
This header declares the Xilinx Video DMA video-node and pipeline structures used by the Xilinx composite media driver.

## Important APIs/data structures
`struct xvip_pipeline` embeds `media_pipeline` and tracks pipeline use count, stream count, DMA count, and the output DMA. `struct xvip_dma` owns a V4L2 video device, media pad, composite-device pointer, per-DMA pipeline, port number, active pixel format, vb2 queue, queued-buffer list, DMA engine channel, alignment, and interleaved DMA template. Public APIs are `xvip_dma_init()` and `xvip_dma_cleanup()`.

## Control flow
No direct runtime flow exists in the header, but `to_xvip_pipeline()` maps a `video_device` pipeline back to `struct xvip_pipeline` when streaming paths need shared pipeline state.

## Dependencies
The header depends on DMA engine, mutex/spinlock/list infrastructure, V4L2 video-device types, videobuf2, and media entities. It forward-declares the composite and format structures defined by sibling Xilinx headers.

## Integration points
`xilinx-vipp.c` allocates and initializes `xvip_dma` instances for graph ports. `xilinx-dma.c` implements the declared init/cleanup and all V4L2/vb2 behavior. The header is the contract between graph construction and DMA streaming.

## Risks
The pipeline counters must be manipulated under the embedded mutex; incorrect use can start or stop upstream entities at the wrong time. DMA alignment and format metadata must stay consistent with the DMA engine and remote subdevice format.

## Test/build signals
Compilation of `xilinx-video.o` verifies the type contract. Runtime signals include successful video-node registration for each DMA port, vb2 queue setup, and pipeline start/stop coordination when streaming.
