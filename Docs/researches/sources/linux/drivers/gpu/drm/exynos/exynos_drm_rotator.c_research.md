# Research: sources/linux/drivers/gpu/drm/exynos/exynos_drm_rotator.c

## Purpose
`exynos_drm_rotator.c` implements the Exynos rotator as a DRM IPP engine. It accepts memory-to-memory image processing tasks, programs source/destination DMA, crop, format, flip, and rotation registers, and completes each task from the hardware interrupt.

## Important APIs and Data Structures
- `struct rot_context` holds the IPP object, DRM/DMA registration state, MMIO base, clock, supported format table, and current task pointer.
- `struct rot_variant` selects per-SoC `exynos_drm_ipp_formats` arrays.
- `rotator_commit()` is the IPP commit callback and programs one `struct exynos_drm_ipp_task`.
- `rotator_irq_handler()` clears hardware status and calls `exynos_drm_ipp_task_done()`.
- Format/limit tables describe RGB888 and NV12 support across S5PV210, Exynos4210, Exynos4212/4412, and Exynos5250 compatible strings.

## Control Flow
Probe allocates `rot_context`, resolves SoC variant data, maps registers, requests the IRQ, gets the `rotator` clock, enables runtime PM autosuspend, and registers as a component. Bind registers DMA ownership and the IPP engine with crop and rotate capabilities. On commit, runtime PM resumes the device, stores the current task, writes source format, source buffer/crop, destination transform, destination buffer, enables IRQs, and sets `ROT_CONTROL_START`. The IRQ handler reads completion versus illegal status, clears pending status, drops the runtime PM reference with autosuspend, and reports success or `-EINVAL` to the IPP core.

## Dependencies
The driver depends on platform resources, device tree match data, clock framework, runtime PM, Exynos DMA registration, the Exynos DRM IPP framework, DRM fourcc definitions, and register macros in `regs-rotator.h`.

## Integration Points
It is exposed as `rotator_driver` and joins the Exynos DRM component graph. The IPP core calls `rotator_commit()` after validating task formats and limits. Exynos GEM/DMA integration is done through `exynos_drm_register_dma()` and `exynos_drm_unregister_dma()`.

## Risks
Only `DRM_FORMAT_NV12` and `DRM_FORMAT_XRGB8888` are translated into hardware format bits in the source format path, so advertised tables must stay aligned with register programming. `rot->task` is a single in-flight pointer and relies on the IPP framework to serialize submissions. Error exits after a successful runtime resume must keep PM references balanced; the normal path balances in the IRQ handler.

## Test and Build Signals
Build coverage comes from enabling the Exynos DRM rotator platform driver. Runtime signals include IPP task completion status, interrupt delivery, autosuspend behavior, and image correctness for crop/rotate/flip on each compatible SoC limit table.
