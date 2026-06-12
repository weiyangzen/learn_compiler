# Research: sources/linux/drivers/gpu/drm/exynos/exynos_drm_scaler.c

## Purpose
`exynos_drm_scaler.c` implements the Exynos scaler as a DRM IPP engine with crop, rotate, scale, and color-conversion support. It maps DRM formats and task rectangles into scaler register programming and completes work from a frame-end or error interrupt.

## Important APIs and Data Structures
- `struct scaler_context` holds the IPP object, DRM/DMA state, MMIO base, up to four clocks, current task, and SoC data.
- `struct scaler_data` provides clock names and supported format tables for Exynos5420 and Exynos5433.
- `struct scaler_format` maps DRM fourcc values to hardware format IDs and chroma tile dimensions.
- `scaler_commit()` is the IPP commit callback.
- `scaler_irq_handler()` clears interrupt status and completes the active IPP task.

## Control Flow
Probe maps registers, requests a threaded IRQ, acquires clocks from match data, enables runtime PM autosuspend, and registers a component. Bind registers DMA access and the IPP engine with crop, rotate, scale, and convert capabilities. On commit, the driver looks up source and destination hardware formats, resumes the device, resets the scaler, stores the task, writes source/destination formats, DMA bases, spans, luma/chroma positions, dimensions, ratios, rotation flags, CSC matrix, timeout, interrupt enable bits, and finally `SCALER_CFG_START_CMD`. The IRQ handler reads and clears `SCALER_INT_STATUS`, disables interrupts, releases runtime PM with autosuspend, and returns success only when `SCALER_INT_STATUS_FRAME_END` is present.

## Dependencies
The file depends on DRM fourcc/blend definitions, Exynos framebuffer and IPP helpers, runtime PM, component framework, platform IRQ/MMIO resources, clocks, and register macros from `regs-scaler.h`.

## Integration Points
The scaler is a component in the Exynos DRM aggregate device and an IPP engine discovered by users of the Exynos IPP ioctl path. DMA mapping is registered through Exynos DRM private DMA helpers. Its format tables advertise linear and Samsung 16x16 tiled variants to the IPP validation layer.

## Risks
`scaler_commit()` assumes `scaler_get_format()` succeeds for both source and destination; that depends on IPP validation keeping unsupported formats away. If `scaler_reset()` fails after runtime resume, the function returns `-EIO` without an obvious runtime PM put in this file. Clock enable/disable loops do not unwind partially enabled clocks on enable failure. Hardware error bits are collapsed to `-EINVAL`, which limits failure diagnostics.

## Test and Build Signals
Build signals come from `CONFIG_DRM_EXYNOS` with compatible scaler nodes. Runtime testing should cover scaling ratios, rotation/reflection combinations, YUV/RGB CSC paths, tiled modifiers, IRQ frame-end completion, timeout/error interrupt handling, and autosuspend clock behavior.
