# Research: sources/linux/drivers/media/platform/renesas/rzv2h-ivc/rzv2h-ivc-video.c

## Purpose
This file implements the RZ/V2H(P) IVC V4L2 video output node and vb2 queue. It accepts user-provided image buffers, programs IVC AXI receive/frame-manager registers, and completes buffers as the device consumes frames.

## Important APIs/data structures
`struct rzv2h_ivc_buf` wraps `vb2_v4l2_buffer`, a queue link, and DMA address. `rzv2h_ivc_formats[]` maps V4L2 Bayer/CRU formats to media-bus codes and MIPI CSI-2 data types. Exported helpers are `rzv2h_ivc_buffer_done()`, `rzv2h_ivc_transfer_buffer()`, `rzv2h_ivc_init_vdev()`, and `rzv2h_deinit_video_dev_and_queue()`.

## Control flow
Queue setup enforces a single plane sized from the active `v4l2_pix_format_mplane`. Queued buffers enter `ivc->buffers.queue`; if streaming, `rzv2h_ivc_transfer_buffer()` pulls one buffer, writes its DMA address to `AXIRX_SADDL_P0`, sets `vvalid_ifp`, and triggers `FM_FRCON`. Starting streaming resumes runtime PM, starts the media pipeline, programs pixel format, dimensions, stride, and vertical blanking, then submits the first buffer. Stopping requests frame-manager stop, polls for completion, returns outstanding buffers as errors, stops the pipeline, and releases PM.

## Dependencies
The file uses V4L2 ioctls, vb2 DMA-contig memory, runtime PM, media pipeline helpers, MIPI CSI-2 data type constants, and register access functions declared in `rzv2h-ivc.h`.

## Integration points
The subdevice file calls `rzv2h_ivc_init_vdev()` after subdev registration. The interrupt/device layer is expected to call `rzv2h_ivc_buffer_done()` and `rzv2h_ivc_transfer_buffer()` around frame-valid events.

## Risks
Only the low 32 bits of the DMA address are written here, so platform DMA addressing assumptions matter. `readl_poll_timeout()` return is ignored during stop, so stop failures are only indirectly visible through buffer errors. The CRU-packed comment conflicts with raw 8/16 entries, so register format expectations need hardware validation.

## Test/build signals
Useful signals are `vb2_queue_init()` success, video node registration, `VIDIOC_ENUM_FMT`, stream-on/off with MMAP or DMABUF buffers, and observed buffer sequence increments from interrupt completion.
