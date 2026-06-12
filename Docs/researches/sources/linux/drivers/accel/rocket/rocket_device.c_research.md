# Research: sources/linux/drivers/accel/rocket/rocket_device.c

## Purpose
Creates the userspace-visible Rocket DRM device that fronts one or more hardware NPU cores and owns the top-level `struct rocket_device`.

## Important APIs/Data Structures
Exports `rocket_device_init()` and `rocket_device_fini()`. The key data structure is `struct rocket_device`, whose embedded `drm_device` and dynamically sized `cores[]` array let one DRM facade schedule across multiple core platform devices.

## Control Flow
`rocket_device_init()` allocates the DRM device with `devm_drm_dev_alloc()`, counts enabled `rockchip,rk3588-rknn-core` nodes in the DT, allocates the core array, sets the DMA mask/segment size, initializes the scheduler mutex, and registers the DRM device. `rocket_device_fini()` asserts that all cores are already gone, then unregisters the DRM device.

## Dependencies
Depends on DRM device registration helpers, devm allocation, OF traversal, DMA mask helpers, and the definitions in `rocket_device.h`.

## Integration Points
Used by `rocket_drv.c` on first-core probe to create the single facade device shared by all later core probes.

## Risks
It counts cores globally from DT compatibility rather than from already-probed devices, so probe ordering and unavailable nodes matter. The facade is registered before individual core init finishes, which is acceptable only because the driver tracks `num_cores` separately and later opens use the active core array.

## Test/Build Signals
Successful DRM registration is the main runtime signal. Warnings in `rocket_device_fini()` catch teardown ordering bugs where cores remain attached during facade destruction.
