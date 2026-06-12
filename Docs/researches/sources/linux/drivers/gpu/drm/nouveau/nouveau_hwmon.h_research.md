# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_hwmon.h

## Purpose
`nouveau_hwmon.h` declares the small wrapper used to register Nouveau with Linux hwmon and exposes init/fini hooks.

## Important APIs/Data Structures
`struct nouveau_hwmon` stores the DRM device and registered hwmon device. `nouveau_hwmon()` returns the device's hwmon wrapper from `nouveau_drm`. Entry points are `nouveau_hwmon_init()` and `nouveau_hwmon_fini()`.

## Control Flow
The header is declarative. Driver setup calls init to register sensors when supported NVKM subdevices exist, and teardown calls fini to unregister and free the wrapper.

## Dependencies
It relies on `nouveau_drm()` from `nouveau_drv.h`, DRM device state, and the implementation's optional Linux HWMON support.

## Integration Points
The `nouveau_drm.hwmon` pointer is the handoff between core device lifecycle and the hwmon implementation.

## Risks
When HWMON is not enabled, callers must still compile and see no functional registration. The inline accessor assumes the DRM private pointer has already been initialized.

## Test/Build Signals
Build with and without `CONFIG_HWMON` should succeed. Runtime signals include `/sys/class/hwmon` registration only when thermal, voltage, or power sensors are available.
