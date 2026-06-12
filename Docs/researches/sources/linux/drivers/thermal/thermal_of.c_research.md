# Research: sources/linux/drivers/thermal/thermal_of.c

## Purpose
This file connects device-tree thermal descriptions to the thermal core. It finds the thermal zone associated with a sensor phandle, parses trips, delays, parameters, critical actions, and cooling maps, then registers a managed thermal zone.

## Important APIs/Data Structures
The exported APIs are `devm_thermal_of_zone_register()` and `devm_thermal_of_zone_unregister()`. Important local helpers include `thermal_of_trips_init()`, `of_thermal_zone_find()`, `thermal_of_monitor_init()`, `thermal_of_parameters_init()`, and `thermal_of_should_bind()`. It fills `struct thermal_trip`, `struct thermal_zone_params`, and `struct cooling_spec`.

## Control Flow
Registration searches `/thermal-zones` for a child whose `thermal-sensors` entry matches the sensor node and id. It parses child `trips`, monitor delays, sustainable power, coefficients, and optional `critical-action`, then overlays `.should_bind` with a cooling-map-aware implementation before calling `thermal_zone_device_register_with_trips()`. After registration, it enables the zone. Managed registration stores the zone in devres and unregisters/disables it on release.

## Dependencies
It depends on OF property/phandle helpers, managed device resources, thermal core registration, cooling-device phandle conventions, and critical action helpers such as `thermal_zone_device_critical_reboot()`.

## Integration Points
Platform thermal sensor drivers call `devm_thermal_of_zone_register()` from probe. Cooling-device binding flows call `.should_bind`, which walks the zone's `cooling-maps` to find matching trip and cooling-device phandles.

## Risks
Device-tree malformation produces hard registration failures for missing trip temperature/hysteresis/type or invalid sensor phandles. The code currently treats OF trip temperatures as writable by setting `THERMAL_TRIP_FLAG_RW_TEMP`, so userspace can alter parsed trip temperatures. Cooling maps depend on `trip->priv` holding the original trip node.

## Test/Build Signals
Build requires OF and thermal core. Runtime signals include successful registration from DT, parsed trip sysfs attributes, functional cooling-map binding, correct delay settings, and devm cleanup on driver removal.
