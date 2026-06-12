# Research: sources/linux/drivers/media/platform/st/sti/bdisp/bdisp-v4l2.c

## Purpose
This file is the BDISP V4L2 memory-to-memory frontend. It registers the platform driver and video node, exposes format/selection/control ioctls, manages vb2 queues, drives mem2mem scheduling, handles interrupts/timeouts, and ties runtime/system PM to the hardware helper layer.

## Important APIs/data structures
Important objects include the supported `bdisp_formats` table, default `bdisp_frame`, context state flags (`BDISP_PARAMS`, `BDISP_SRC_FMT`, `BDISP_DST_FMT`, stop/abort bits), `v4l2_m2m_ops`, `vb2_ops`, `v4l2_ioctl_ops`, `v4l2_file_operations`, `dev_pm_ops`, and the platform driver match table. Context helpers protect `ctx->state`, map queue types to `src`/`dst`, and collect DMA addresses from queued vb2 buffers.

## Control flow
`bdisp_probe` maps resources, initializes locks, clocks, queues, mem2mem, video registration, debugfs, IRQs, and PM. `bdisp_open` creates a per-file context with defaults, controls, m2m context, and hardware nodes. Users negotiate formats/crops via ioctl handlers, enqueue output/capture buffers, and call streamon. When mem2mem schedules a job, `bdisp_device_run` resolves source/destination DMA addresses, calls `bdisp_hw_update`, starts a timeout, and waits for IRQ completion. IRQ top/thread handlers clear hardware status and finish the active job; timeout or abort paths complete buffers with error and reset/stop state. Release tears down controls, m2m context, and node memory.

## Dependencies
The file depends on V4L2 core, v4l2-mem2mem, videobuf2 DMA-contig, platform devices, clocks, runtime PM, interrupts, and BDISP helpers from `bdisp.h`/`bdisp-hw.c`.

## Integration points
It is the user/kernel boundary for BDISP. It converts V4L2 pixel formats, crop/compose rectangles, hflip/vflip controls, and vb2 buffers into `bdisp_ctx` fields consumed by `bdisp_hw_update`. It also exposes module metadata and OF compatible matching.

## Risks
Queue stop/abort and timeout races are the main lifecycle risks. Format alignment, bytesperline, sizeimage, crop containment, and plane address calculation must stay consistent with hardware descriptor generation. PM transitions must not suspend the clock while a queued job or threaded IRQ is still active.

## Test/build signals
Build signals are module registration and successful linking with BDISP hardware/debug helpers. Runtime signals include `/dev/video*` registration, `VIDIOC_QUERYCAP`, format negotiation, vb2 queue setup, successful transform completion, IRQ arrival before `BDISP_WORK_TIMEOUT`, and clean suspend/resume/open/release cycles.
