# Research: sources/linux/drivers/gpu/drm/exynos/exynos_drm_gsc.c

## Purpose
This file implements the Exynos GScaler hardware as a DRM IPP backend. It supports memory-to-memory crop, rotate, scale, and format conversion with SoC-specific size limits, tiled formats, filter coefficients, runtime PM, and IRQ-driven completion.

## Important APIs/data structures
- `struct gsc_context` embeds `struct exynos_drm_ipp` and stores DRM/device pointers, DMA private state, active task, formats, registers, clocks, scaler state, ID, IRQ, and rotation capability.
- `struct gsc_scaler` stores prescaler shift/ratios and main scaler ratios.
- `struct gsc_driverdata` provides format limits and clock names per compatible.
- `gsc_commit()` resumes hardware, resets it, programs source/destination format, transform, size, addresses, scaler, and starts one-shot processing.
- `gsc_abort()` resets hardware and completes active work with `-EIO`.
- `gsc_irq_handler()` reports overflow/frame completion and completes the active IPP task.

## Control flow
Probe allocates context, builds linear and Samsung 16x16 tiled format arrays from match-data limits, gets all variant clocks, maps MMIO, requests IRQ, enables autosuspend runtime PM, and adds a component. Component bind registers DMA and registers an IPP backend with crop/rotate/scale/convert capabilities. The shared IPP ioctl layer validates task buffers and calls `gsc_commit()`. Hardware completion or error is handled in IRQ context, where the active task is completed and runtime PM autosuspend is scheduled.

## Dependencies
The file depends on GSC register definitions, Linux clocks, platform resources, runtime PM, component framework, DRM IPP/GEM/DMA helpers, DRM fourcc formats, and Samsung tiling modifiers. The scaler code uses large horizontal and vertical coefficient tables.

## Integration points
The master driver registers `gsc_driver` as an optional component. The shared IPP layer exposes GSC resources, limits, formats, and scheduling through Exynos IPP ioctls. DMA registration ensures GSC can access GEM buffer addresses.

## Risks
Scaler ratio and coefficient selection are hardware-sensitive, and per-SoC limits differ. IRQ handling sets `err` on overflow or bad buffer index but still completes the active task, so userspace sees a failed completion rather than a hang. Reset failure in `gsc_commit()` must release runtime PM and clear `ctx->task`; that path is present but important. Multi-clock enable order must be mirrored by suspend cleanup.

## Test/build signals
Build coverage requires `CONFIG_DRM_EXYNOS_GSC`. Runtime signals include IPP resource enumeration, valid limits for Exynos5250/5420/5433 compatibles, successful one-shot conversions, tiled format handling, overflow error reporting, and runtime PM clock gating.
