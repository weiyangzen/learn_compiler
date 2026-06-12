# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_hwmon.c

## Purpose
`nouveau_hwmon.c` exposes Nouveau temperature, fan, PWM, voltage, and power readings/settings through the Linux hwmon framework.

## Important APIs/Data Structures
The file defines hwmon visibility/read/write callbacks, the `nouveau_chip_info` registration descriptor, legacy-style special sysfs groups for fan PWM min/max and auto temperature points, and public `nouveau_hwmon_init()`/`nouveau_hwmon_fini()`.

## Control Flow
Init checks for `iccsense`, `therm`, or `volt` NVKM subdevices, allocates `struct nouveau_hwmon`, selects special attribute groups when thermal/fan controls are usable, and registers `hwmon_device_register_with_info()`. Visibility callbacks hide unsupported attributes based on subdevice presence and sensor availability. Read callbacks convert NVKM units to hwmon units and reject live readings while switcheroo power state is off. Write callbacks forward threshold/PWM changes to `nvkm_therm` attributes.

## Dependencies
It depends on Linux hwmon/sysfs, optional ACPI, NVKM thermal/voltage/current-sense subdevices, and `nvxx_*` accessors from `nouveau_drv.h`.

## Integration Points
The driver core calls init/fini around device lifetime. Userspace consumes the exported hwmon channels and special attributes; NVKM subdevices provide the actual sensor and control operations.

## Risks
Visibility probes may call sensor functions, so unavailable or powered-off hardware must be handled defensively. Write paths trust `attr_set`/`fan_set` return values and must preserve unit conversion. Init currently returns errors from failed hwmon registration after allocating `drm->hwmon`; callers need normal teardown on probe failure.

## Test/Build Signals
Build with `CONFIG_HWMON` enabled and disabled. Runtime signals include visible `temp`, `fan`, `pwm`, `in`, and `power` attributes matching available NVKM subdevices, correct millidegree/millivolt/microwatt units, and clean unregister on driver unload.
