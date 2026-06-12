# Research: sources/linux/drivers/media/platform/amlogic/c3/isp/c3-isp-capture.c

## Purpose
This file implements the three Amlogic C3 ISP capture video devices. It exposes multi-planar V4L2 capture nodes, validates media links to resizers, configures the WRMIFX3 write-memory interfaces, manages vb2 DMA-contig queues, handles streaming start/stop, and completes capture buffers from ISR context.

## Important APIs/Data Structures
The core table is `cap_formats[]`, mapping media bus codes and V4L2 fourccs to hardware format, plane, UV swap, input-bit, pixel-bit, and chroma subsampling values. Important functions include `c3_isp_cap_wrmifx3_buff()`, `c3_isp_cap_wrmifx3_format()`, `c3_isp_cap_start()`, `c3_isp_cap_stop()`, `c3_isp_cap_done()`, `c3_cap_try_fmt()`, `c3_isp_cap_link_validate()`, vb2 operations, `c3_isp_captures_register()`, `c3_isp_captures_unregister()`, and `c3_isp_captures_isr()`.

## Control Flow
Registration initializes three capture structures, defaulting to 1920x1080 NV12M, binds each capture to its matching resizer, initializes queues/pads/video nodes, and registers devices. Format ioctls clamp dimensions, choose a supported format, compute aligned plane strides and sizes, and store active format state. Streaming starts the media pipeline, allocates a dummy DMA buffer for underrun protection, resumes runtime PM, programs the active buffer and WRMIFX3 format registers, enables the hardware path, then enables the upstream resizer stream. Stop disables the path, returns active/pending buffers with error, disables streams, drops runtime PM, destroys the dummy buffer, and stops the pipeline. ISR completion timestamps and completes the active buffer, then programs the next queued buffer or dummy buffer.

## Dependencies
The file depends on runtime PM, V4L2 controls/events/ioctls/media-controller helpers, vb2 DMA-contig memory, `c3-isp-common.h`, and `c3-isp-regs.h`. Hardware access goes through `c3_isp_write()` and `c3_isp_update_bits()`.

## Integration Points
This component is linked into `c3-isp.o` and called by the main device driver during registration/unregistration and interrupt handling. It integrates with resizer subdevs through media links and `v4l2_subdev_enable_streams()`, and with the shared ISP media pipeline through `video_device_pipeline_start()`.

## Risks
The dummy buffer prevents hardware writes from targeting invalid memory when userspace has no buffer queued; failure to allocate it aborts streaming. Buffer state is shared with ISR context and protected by `buff_lock`. `s_fmt` does not check `vb2_is_busy()`, so format changes while buffers exist would need scrutiny. Link validation requires exact width, height, and bus-code match between resizer output and capture format.

## Test/Build Signals
Build signals include successful linking with common register macros and ISP accessors. Runtime signals include three `c3-isp-cap%u` video nodes, valid media links from resizers, successful `VIDIOC_STREAMON`, WRMIF path enables for each capture ID, monotonically timestamped completed buffers, and clean error return of queued buffers on stream stop or start failure.
