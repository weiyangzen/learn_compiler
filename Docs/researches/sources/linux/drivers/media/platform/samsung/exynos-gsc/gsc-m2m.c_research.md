# Research: sources/linux/drivers/media/platform/samsung/exynos-gsc/gsc-m2m.c

## Purpose
This file implements the V4L2 memory-to-memory node for the Samsung Exynos5 G-Scaler. It exposes a `/dev/video*` mem2mem device, owns per-open `gsc_ctx` allocation, wires vb2 queues to `v4l2_m2m`, and drives the GSC hardware register programming path when a queued source/destination pair is scheduled.

## Important APIs/data structures
The central API surface is `gsc_register_m2m_device()` / `gsc_unregister_m2m_device()`, the `gsc_m2m_ioctl_ops`, `gsc_m2m_fops`, `gsc_m2m_qops`, and `gsc_m2m_ops`. Important state lives in `struct gsc_ctx`, `struct gsc_dev`, `struct gsc_frame`, `struct gsc_addr`, and `struct gsc_dev->m2m`. Format and crop state is stored in `ctx->s_frame` and `ctx->d_frame`; state bits such as `GSC_PARAMS`, `GSC_SRC_FMT`, `GSC_DST_FMT`, `GSC_CTX_STOP_REQ`, and `GSC_CTX_ABORT` gate reconfiguration and shutdown.

## Control flow
Open allocates a context, creates a private control handler, initializes source and destination defaults, and creates a `v4l2_m2m_ctx`. Queue setup derives plane count and payload sizes from the selected frame format. `gsc_m2m_device_run()` is the scheduler entry: it marks the hardware pending, detects context changes, resolves DMA addresses with `gsc_prepare_addr()`, writes input/output addresses, optionally reprograms format, paths, scaler, rotation, and alpha registers, then triggers shadow-register update and enables the engine. Completion flows through `gsc_m2m_job_finish()`, which removes one source and one destination buffer, copies timestamp metadata, completes both vb2 buffers, and notifies `v4l2_m2m`.

## Dependencies
It depends on V4L2 ioctl helpers, videobuf2 DMA-contiguous memory, the V4L2 mem2mem framework, runtime PM, and GSC core helpers from `gsc-core.h`. Hardware programming is delegated to `gsc-regs.c` functions such as `gsc_hw_set_input_addr()`, `gsc_hw_set_in_image_format()`, and `gsc_hw_set_sfr_update()`.

## Integration points
The file registers the GSC mem2mem video node into the device's `v4l2_dev` and shares the hardware with other GSC modes through `gsc->state`, `gsc->lock`, and `gsc->slock`. V4L2 userspace reaches it through format, buffer, stream, and selection ioctls. Runtime PM is acquired on queue streaming start and released on stop.

## Risks
Stop and abort paths depend on interrupt-driven clearing of `GSC_CTX_STOP_REQ`; a missing interrupt can force timeout/error completion. `gsc_m2m_s_selection()` has to preserve scaler limits across source and destination crop changes, so mistakes there can program unsupported ratios. `gsc_get_bufs()` assumes both queued buffers are present when the mem2mem core schedules the job. Register reconfiguration is protected by the spinlock, but any helper that sleeps would be unsafe in this path.

## Test/build signals
Build coverage requires `CONFIG_VIDEO_SAMSUNG_EXYNOS_GSC`-style GSC support and the media/vb2 mem2mem stack. Runtime signals include successful video-device registration, `VIDIOC_QUERYCAP`, `REQBUFS` limit enforcement against variant buffer counts, stream-on rejection until both source and destination formats are set, and frame completion through paired source/destination dequeues.
