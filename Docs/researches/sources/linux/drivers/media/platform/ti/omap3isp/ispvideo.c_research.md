# Research: sources/linux/drivers/media/platform/ti/omap3isp/ispvideo.c

## Purpose
`ispvideo.c` implements the generic OMAP3 ISP V4L2 video-node layer. It bridges media-controller graph state, subdevice formats, videobuf2 queues, DMA-contiguous buffers, and ISP pipeline start/stop semantics for capture and output nodes.

## Important APIs/Data Structures
The exported API includes `omap3isp_video_init()`, cleanup, register/unregister, `omap3isp_video_buffer_next()`, stream cancel/resume helpers, `omap3isp_video_remote_pad()`, and `omap3isp_video_format_info()`. Internal format conversion uses the static `formats[]` table of media-bus codes, truncated/uncompressed/flavor variants, pixel formats, bus width, and bytes per pixel. `struct isp_video`, `struct isp_video_fh`, `struct isp_pipeline`, and `struct isp_buffer` from `ispvideo.h` drive all queue and stream behavior.

## Control Flow
Open allocates a file handle, gets ISP power, initializes a vb2 queue, and seeds a default UYVY format. Format ioctls convert between pixel and media-bus formats and validate against the connected subdevice. STREAMON starts a media pipeline, checks graph data, validates external subdevice pixel rate, records pipeline state, and calls `vb2_streamon()`. Queue callbacks validate DMA alignment, add buffers to IRQ queues, update pipeline readiness bits, and start single-shot pipelines when both memory-to-memory sides have buffers. ISR users call `omap3isp_video_buffer_next()` to complete the current buffer, propagate frame numbers, clear queue state, and return the next buffer if any. STREAMOFF stops hardware, cancels queued buffers, stops the media pipeline, and releases graph enumeration state.

## Dependencies
The file depends on Linux clock/MM/scatterlist/vmalloc helpers, V4L2 device/ioctl/media-controller helpers, and `videobuf2-dma-contig`. It calls local ISP power, pipeline, and rate helper functions through `isp.h`, and it relies on linked subdevices to implement pad format and selection operations.

## Integration Points
All OMAP3 ISP modules that expose video nodes use `struct isp_video_operations.queue` to resume or program hardware when the first buffer is queued. The media graph determines remote subdevices and far-end video nodes. External sensor/source checks read active formats and the `V4L2_CID_PIXEL_RATE` control, then compare rates against ISP pipeline limits. Resizer code uses these helpers for memory input and capture output sequencing.

## Risks
Pipeline state is split between vb2 queue state, media-pipeline state, per-video DMA queue flags, and `struct isp_pipeline` bit flags; missed transitions can hang streaming or complete buffers with the wrong state. DMA addresses must remain 32-byte aligned, and bytes-per-line alignment affects hardware programming outside this file. Memory-to-memory single-shot start depends on both input and output queues being ready under spinlock. Error paths during stream start must clear DMA queues to avoid later interrupts touching freed buffers.

## Test/Build Signals
Build signals include successful compilation with media controller, V4L2 ioctl, and vb2 DMA-contig support. Runtime signals include open/release reference accounting, format negotiation against remote pads, MMAP/USERPTR buffer lifecycle, STREAMON/STREAMOFF in capture and memory-to-memory modes, correct frame sequence/timestamp delivery, underrun flag behavior, and rejection of unsupported pixel rates or misaligned buffers.
