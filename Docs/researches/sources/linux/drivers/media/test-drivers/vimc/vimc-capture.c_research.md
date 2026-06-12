# Research: sources/linux/drivers/media/test-drivers/vimc/vimc-capture.c

## Purpose
`vimc-capture.c` implements VIMC video capture entities. It exposes V4L2 video nodes backed by vb2 queues, receives processed frames from the VIMC streamer, copies them into queued capture buffers, and participates as a sink entity in the media graph.

## Important APIs and Data Structures
`vimc_capture_device` embeds `vimc_ent_device`, `video_device`, a `v4l2_pix_format`, `vb2_queue`, queued-buffer list, locks, sequence counter, `vimc_stream`, and a sink pad. `vimc_capture_buffer` wraps `vb2_v4l2_buffer`. Major callbacks include V4L2 ioctl ops for format and buffer management, `vimc_capture_qops`, `vimc_capture_process_frame()`, `vimc_capture_add()`, `vimc_capture_unregister()`, and `vimc_capture_release()`.

## Control Flow
Entity creation allocates the capture device, initializes one sink pad, sets a default RGB24 format, configures a vb2 queue using vmalloc or dma-contig according to `vimc_allocator`, registers the video device, and returns the embedded VIMC entity. Stream-on starts the media pipeline, starts `vimc_streamer_s_stream()`, and resets sequence. Each incoming frame dequeues one queued vb2 buffer, copies frame bytes, timestamps it, sets payload, and completes it.

## Dependencies
This file depends on V4L2 ioctl helpers, videobuf2 core and memory backends, VIMC shared format helpers from `vimc-common.h`, and streaming orchestration from `vimc-streamer.h`.

## Integration Points
`vimc-core.c` instantiates capture entities for raw and RGB/YUV capture nodes. `vimc-streamer.c` calls `ved.process_frame` to deliver frames. Media link validation uses `vimc_vdev_link_validate()` through `vimc_capture_mops`.

## Risks
Frame copy size is based on the capture node format and assumes upstream links have been validated to match. Empty buffer queues cause `ERR_PTR(-EAGAIN)`, dropping the frame path for that streamer iteration. Queue locking uses spinlocks by design as a reference pattern even though frames are generated in a thread.

## Test and Build Signals
Build should validate vb2 callback signatures and allocator selection. Runtime tests should enumerate formats and frame sizes, set formats while idle, verify `-EBUSY` while queued or streaming, stream through both vmalloc and dma-contig modes, and confirm sequence/timestamp/payload handling.
