# Research: sources/linux/include/linux/thermal.h

## Purpose
Declares the thermal framework API for thermal zones, trip points, cooling devices, notifications, and power-management integration.

## Important APIs/Data Structures
Important declarations include `enum thermal_trend`, `enum thermal_notify_event`, `struct thermal_trip`, `struct cooling_spec`, `struct thermal_zone_device_ops`, `struct thermal_cooling_device_ops`, `struct thermal_cooling_device`, and `struct thermal_zone_params`. APIs register zones and cooling devices, iterate and update trips, query temperatures, bind cooling devices, enable/disable zones, and handle suspend/resume.

## Control Flow
Thermal drivers register zones with trip points and ops. The framework polls or receives updates, invokes `get_temp()`, evaluates trips, binds cooling devices through `should_bind()`, and calls cooling ops to adjust states. Notifications describe samples, trip changes, device state changes, and threshold events.

## Dependencies
The header depends on device tree, IDR, device core, sysfs, workqueue, and thermal UAPI definitions. `CONFIG_THERMAL_OF` and `CONFIG_THERMAL` control provider availability and stubs.

## Integration Points
Sensor drivers, cooling-device drivers, device tree thermal descriptions, hwmon exposure, governors, sysfs, and PM hooks all integrate through this header.

## Risks
Temperatures are in millicelsius and invalid values use `THERMAL_TEMP_INVALID`. Disabled configurations return `ERR_PTR(-ENODEV)` or `-ENODEV`. Ops must tolerate concurrent framework calls and cooling-device list locking.

## Test/Build Signals
Build with thermal core and OF thermal on/off. Runtime tests should validate zone registration, trip updates, cooling-state changes, sysfs/hwmon exposure, suspend/resume notifications, and fallback stubs.
