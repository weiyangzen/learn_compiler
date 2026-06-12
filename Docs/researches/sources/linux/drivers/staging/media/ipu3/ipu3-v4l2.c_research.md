# Research: sources/linux/drivers/staging/media/ipu3/ipu3-v4l2.c

## Purpose
This file implements the V4L2/media-controller front end for the IPU3 ImgU driver. It exposes video and metadata nodes, subdevice pads and controls, vb2 queue operations, media link setup, format negotiation, and registration/unregistration of the IPU3 ImgU media graph.

## Important APIs/Data Structures
- V4L2 subdevice callbacks: `imgu_subdev_open`, `imgu_subdev_s_stream`, `imgu_subdev_get_fmt`, `imgu_subdev_set_fmt`, `imgu_subdev_get_selection`, and `imgu_subdev_set_selection`.
- vb2 callbacks: `imgu_vb2_buf_init`, `imgu_vb2_buf_cleanup`, `imgu_vb2_buf_queue`, `imgu_vb2_queue_setup`, `imgu_vb2_start_streaming`, and `imgu_vb2_stop_streaming`.
- ioctl callbacks handle capability, format enumeration, get/try/set format, and metadata format queries.
- `formats[]` and `meta_fmts[]` describe supported pixel and metadata node formats.
- Registration helpers create `video_device`, `media_pad`, `vb2_queue`, V4L2 controls, and subdevice entities for each pipe.

## Control Flow
Open/setup initializes subdevice try formats and default rectangles. Media links mark which nodes are enabled. Format setters clamp or propagate pad/video formats into CSS-compatible dimensions. Queued vb2 buffers are mapped and put on per-node lists, then streaming starts when all required nodes are active. Start streaming powers the runtime PM device, calls `imgu_s_stream()`, and queues initial buffers. Stop streaming disables streaming, returns outstanding buffers, and unwinds runtime PM state. Registration builds each pipe's subdevice and five video/meta nodes, then registers the media device.

## Dependencies
- Linux V4L2, media controller, vb2, and runtime PM APIs.
- Local `ipu3.h` for core structs and node constants.
- Local `ipu3-dmamap.h` for DMA mapping used during vb2 buffer lifecycle.
- Core streaming and queueing entry points from `ipu3.c`, especially `imgu_s_stream()` and `imgu_queue_buffers()`.

## Integration Points
This is the bridge between user space V4L2 applications and the IPU3 CSS backend. It integrates with media graph links, vb2 buffer ownership, the PCI device runtime PM lifecycle, and the `imgu_device`/`imgu_media_pipe` state shared with interrupt and CSS queue handling.

## Risks
Format propagation and crop/compose selection must stay consistent with firmware constraints, or streaming can start with invalid CSS frame sizes. Buffer lifetime is shared between vb2, DMA mapping, and CSS queueing; premature cleanup or missing returns can leak buffers or hang userspace. Runtime PM and streaming locks must prevent suspend from racing buffer queueing. Link setup determines which nodes require real buffers versus dummy buffers, so mistakes can silently route dummy data.

## Test/Build Signals
Compile coverage verifies V4L2/vb2 callback signatures. Runtime signals include successful media graph enumeration, `v4l2-compliance`, format negotiation, stream-on/off on all nodes, metadata capture, and suspend/resume while buffers are queued.
