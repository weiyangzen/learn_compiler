# Research: sources/linux/drivers/media/platform/samsung/exynos4-is/fimc-m2m.c

## Purpose
This file implements the FIMC memory-to-memory V4L2 device. It schedules source and destination vb2 buffers through the V4L2 mem2mem framework and programs the FIMC scaler, color conversion, rotation, effect, and DMA paths for one-shot frame processing.

## Important APIs/Data Structures
The main public functions are `fimc_register_m2m_device()`, `fimc_unregister_m2m_device()`, and `fimc_m2m_job_finish()`. Per-open state is `struct fimc_ctx`, which owns source and destination `struct fimc_frame` objects and a `v4l2_m2m_ctx`. Queue operations are in `fimc_qops`; device execution is `fimc_device_run()`; ioctl handling is in `fimc_m2m_ioctl_ops`.

## Control Flow
Open allocates a context, creates controls, initializes mem2mem queues, sets DMA input/output paths, and installs default RGB32 formats. Stream start gets runtime PM; stop waits for pending hardware shutdown, marks remaining buffers as error, and drops runtime PM. When both source and destination buffers are ready, `fimc_device_run()` prepares DMA offsets and addresses, reprograms hardware if parameters changed, writes input and output addresses, enables capture/scaler, and activates input DMA. IRQ completion elsewhere calls `fimc_m2m_job_finish()`.

## Dependencies
It depends on V4L2 mem2mem, vb2 DMA-contig, runtime PM, common FIMC core helpers, register helpers from `fimc-reg.c`, and the media-device registration context.

## Integration Points
The platform FIMC device registers this M2M video node against the shared `v4l2_device`. The same FIMC hardware also supports capture, so open rejects M2M use while capture is busy. Hardware programming uses common register helpers shared with capture paths.

## Risks
Context switching between clients forces reprogramming through `FIMC_PARAMS`; stale state could affect transforms if that flag is missed. Scaler ratio validation is central to selection changes. Stop waits for shutdown with a timeout and then completes queued buffers as errors, so hanging hardware can surface as dropped work.

## Test/Build Signals
Build requires V4L2 mem2mem and vb2 DMA-contig support. Runtime tests should cover output/capture queue setup, format negotiation, crop/compose selection limits, rotation/flip/scaling combinations, concurrent open rejection against capture mode, and abort/streamoff behavior.
