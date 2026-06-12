# Research: sources/linux/drivers/accel/rocket/rocket_device.h

## Purpose
Declares the Rocket DRM facade device and the helper macro used to recover it from an embedded `drm_device`.

## Important APIs/Data Structures
`struct rocket_device` embeds `struct drm_device`, a scheduler mutex, a pointer to the core array, and the current core count. It also declares `rocket_device_init()`, `rocket_device_fini()`, and `to_rocket_device()`.

## Control Flow
No runtime logic exists here, but the struct layout is central to open, submit, and probe/remove code across the driver.

## Dependencies
Includes DRM device types, IOMMU/platform headers, and `rocket_core.h` for the core struct definition.

## Integration Points
Shared by `rocket_device.c`, `rocket_drv.c`, and `rocket_job.c`. The scheduler mutex in this struct serializes cross-core job arming in `rocket_job.c`.

## Risks
Low risk beyond ABI drift within the driver. Because the struct embeds `drm_device`, misuse of `to_rocket_device()` would corrupt assumptions across the entire subsystem.

## Test/Build Signals
Compilation across the Rocket translation units is the main signal. Runtime usage is validated indirectly through successful probe/open/submit paths.
