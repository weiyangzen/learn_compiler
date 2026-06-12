# Research: sources/linux/drivers/media/platform/renesas/vsp1/vsp1_histo.c

## Purpose
This file implements the shared VSP1 histogram/statistics infrastructure used by HGO and HGT. It provides a statistics subdevice plus a V4L2 metadata capture node backed by a vmalloc vb2 queue.

## Important APIs/data structures
Key APIs are `vsp1_histogram_init()`, `vsp1_histogram_destroy()`, `vsp1_histogram_buffer_get()`, and `vsp1_histogram_buffer_complete()`. It uses `struct vsp1_histogram`, `struct vsp1_histogram_buffer`, a metadata `video_device`, a single sink media pad for the video node, an IRQ queue, and a readout wait queue.

## Control flow
Queued metadata buffers enter `histo->irqqueue`. Frame-end code from HGO/HGT calls `vsp1_histogram_buffer_get()`, which removes one buffer and marks readout active; after register readout, `vsp1_histogram_buffer_complete()` timestamps, sets payload size, completes the buffer, clears readout, and wakes stop-streaming waiters. Subdev selection logic manages crop and compose/downsampling rectangles. Video ioctls expose a fixed metadata format and buffer size.

## Dependencies
It depends on V4L2 ioctl/subdev APIs, vb2 vmalloc memory, media entity setup, VSP1 entity helpers, and pipeline sequence numbers.

## Integration points
`vsp1_hgo.c` and `vsp1_hgt.c` call into this file for initialization and buffer lifecycle. `vsp1_drv.c` creates immutable links from histogram subdevice source pads to their metadata video nodes.

## Risks
`histo_stop_streaming()` iterates queued buffers and waits for active readout under IRQ lock, so lock ordering is important. Metadata queue type and fixed buffer size must match the block-specific `data_size`. Source pad format is metadata-only and frame-size enumeration returns `-ENOTTY` outside the sink.

## Test/build signals
Signals include successful vb2 queue initialization, video node registration, meta format ioctls, no readout deadlocks on streamoff, and complete metadata buffers with copied timestamps/sequences.
