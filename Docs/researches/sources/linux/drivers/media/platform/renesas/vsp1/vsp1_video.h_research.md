# Research: sources/linux/drivers/media/platform/renesas/vsp1/vsp1_video.h

## Purpose
`vsp1_video.h` declares the VSP1 video-node wrapper, vb2 buffer wrapper, and lifecycle APIs used to bind RPF/WPF entities to V4L2 video devices.

## Important APIs/Data Structures
`struct vsp1_vb2_buffer` extends `vb2_v4l2_buffer` with an IRQ queue node and `vsp1_rwpf_memory` DMA addresses. `struct vsp1_video` stores the owning VSP1 device, associated RWPF, video device, media pad, vb2 queue, queue lock, IRQ lock, IRQ queue, V4L2 buffer type, and pipeline bit index. Public APIs are `vsp1_video_suspend()`, `vsp1_video_resume()`, `vsp1_video_create()`, and `vsp1_video_cleanup()`.

## Control Flow
The header itself has no executable flow. It defines the shared state used by queue setup, buffer prepare/queue, stream-on/off, frame-end completion, and suspend/resume handling in `vsp1_video.c`.

## Dependencies
It depends on list handling, mutex/spinlock types, media entity types, video device and vb2 V4L2 types, plus RWPF memory declarations.

## Integration Points
`vsp1_video.c` implements the declared API. RPF/WPF creation code passes RWPFs to `vsp1_video_create()` elsewhere in the driver. RPF/WPF configuration reads current `rwpf->mem` values that originate in `struct vsp1_vb2_buffer`.

## Risks
The `pipe_index` encoding is critical to `buffers_ready`; WPF uses bit 0 and inputs use incremented indices. The IRQ queue is manipulated from both queueing and frame-end contexts, requiring strict spinlock use.

## Test/Build Signals
Compile coverage comes from the video implementation and device initialization. Runtime signals include correct `/dev/video*` registration, buffer DMA address tracking, sequence numbers, and clean stream-off buffer return.
