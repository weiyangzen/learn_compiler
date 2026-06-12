# Research: sources/linux/drivers/gpu/drm/exynos/exynos_drm_fimc.c

## Purpose
This file implements the Exynos FIMC image processor as a DRM IPP backend. It programs memory-to-memory format conversion, cropping, scaling, rotation, tiled formats, DMA addresses, IRQ completion, clocks, runtime PM, and component/IP P registration.

## Important APIs/data structures
- `struct fimc_context` embeds `struct exynos_drm_ipp`, stores DRM/device pointers, DMA private state, active task, formats, registers, lock, clocks, scaler state, ID, and IRQ.
- `struct fimc_scaler` stores range/bypass/upscale flags and horizontal/vertical ratios.
- `fimc_commit()` validates runtime PM, stores the active task, programs source/destination format, transform, size, addresses, scaler, then starts hardware.
- `fimc_abort()` resets hardware and completes the active task with `-EIO`.
- `fimc_irq_handler()` clears interrupts, checks overflow/frame end, completes the IPP task, disables the completed destination buffer, and stops the engine.
- `exynos_drm_check_fimc_device()` filters FIMC devices by OF alias and `fimc_devs` module parameter.

## Control flow
Probe filters devices, allocates context, constructs linear and tiled IPP format arrays with per-device limits, maps registers, requests IRQ, gets clocks, enables autosuspend runtime PM, and adds a component. Component bind registers DMA and exposes the IPP backend with crop, rotate, scale, and convert capabilities. When userspace submits an IPP task, the shared IPP layer validates buffers and then calls `fimc_commit()`. Hardware completion enters the IRQ handler, which completes the task through `exynos_drm_ipp_task_done()` and releases runtime PM by autosuspend.

## Dependencies
The file depends on FIMC register definitions from local include files, Linux clocks, platform resources, IRQs, runtime PM, OF aliases, and the Exynos DRM IPP/DMA/GEM interfaces. It also relies on DRM fourcc values and Samsung tiling modifiers.

## Integration points
The master driver includes FIMC as a component driver flagged with `DRM_FIMC_DEVICE`, so it only matches devices accepted by `exynos_drm_check_fimc_device()`. The shared IPP layer provides ioctl validation and scheduling. DMA registration joins FIMC to the DRM buffer address space.

## Risks
Register programming is format-specific and rotation-sensitive; mistakes in format order, tiled handling, or plane address setup can corrupt output. The IRQ handler returns `IRQ_NONE` on overflow or missing frame end after clearing IRQ state, which can complicate diagnostics. `ctx->task` is a single active pointer, so task completion, abort, and runtime PM ordering must remain serialized by the IPP layer. Device selection depends on alias IDs and the module parameter mask.

## Test/build signals
Build coverage requires `CONFIG_DRM_EXYNOS_FIMC`. Runtime signals include successful `drm fimc registered` logging, IPP resource enumeration, accepted format/limit queries, successful blocking and nonblocking IPP commits, IRQ completion, autosuspend clock gating, and correct behavior for tiled NV12/NV21.
