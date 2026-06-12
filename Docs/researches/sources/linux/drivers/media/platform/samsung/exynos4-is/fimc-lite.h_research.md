# Research: sources/linux/drivers/media/platform/samsung/exynos4-is/fimc-lite.h

## Purpose
This header defines the FIMC-LITE driver's shared data structures, constants, pad layout, state bits, and queue helpers. It is used by both the high-level driver and register-programming layer.

## Important APIs/Data Structures
Important definitions include `FIMC_LITE_DRV_NAME`, device limits, default dimensions, state-bit enum, pad indices, `struct flite_drvdata`, `struct fimc_lite_events`, `struct flite_frame`, `struct flite_buffer`, and `struct fimc_lite`. Inline helpers manage active and pending buffer queues and test whether the device is active.

## Control Flow
The header's inline queue helpers provide the primitives used by `fimc-lite.c` to move buffers from pending to active and from active to vb2 completion. State bits guide transitions among pending, running, streaming, suspended, in-use, and configuration-update states.

## Dependencies
It includes Linux IO, platform, scheduler, spinlock, V4L2, controls, media entity, videobuf2, media-bus, and Exynos FIMC interface headers. It relies on `struct fimc_fmt` from shared FIMC definitions.

## Integration Points
`struct fimc_lite` contains both the V4L2 subdevice and `exynos_video_entity`, allowing `media-dev.c` to register it and create media links. The `sensor` member links the selected upstream sensor or CSIS subdev to runtime hardware initialization.

## Risks
The inline pop helpers assume the relevant list is non-empty; callers must enforce that. `payload` and `FLITE_MAX_PLANES` currently model only one memory plane, matching the listed formats but limiting future multiplanar expansion. State bits are shared between IRQ, vb2, PM, and file operations, so locking must remain consistent.

## Test/Build Signals
Compile tests catch structure-field drift between register and driver files. Runtime tests should exercise queue ordering, state transitions under streamoff and suspend, and both DMA and ISP pad usage.
