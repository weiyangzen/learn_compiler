# Research: sources/linux/drivers/thermal/ti-soc-thermal/ti-thermal-common.c

## Purpose
This file is the thermal-framework glue for TI bandgap sensors. It exposes bandgap sensors as thermal zones, computes hotspot-adjusted temperatures, registers optional CPU cooling, adds hwmon sysfs, and schedules thermal updates on hardware alerts.

## Important APIs/Data Structures
Public functions are `ti_thermal_expose_sensor()`, `ti_thermal_remove_sensor()`, `ti_thermal_report_sensor_temperature()`, `ti_thermal_register_cpu_cooling()`, and `ti_thermal_unregister_cpu_cooling()`. Local state is `struct ti_thermal_data`, which stores zone pointers, cpufreq policy, cooling device, work item, bandgap pointer, and sensor id.

## Control Flow
Exposure builds or reuses per-sensor data, registers a device-tree thermal zone with `devm_thermal_of_zone_register()`, stores data back into the bandgap object, writes a 250 ms update interval, and adds hwmon files. Temperature reads call `ti_bandgap_read_temperature()`, optionally subtract PCB-zone temperature, choose slope/constant values, and return hotspot-adjusted temperature. Alert reporting schedules work that calls `thermal_zone_device_update()`. CPU cooling registration is skipped for DT-described thermal sensors and otherwise registers cpufreq cooling for CPU 0.

## Dependencies
It depends on thermal core APIs, OF, workqueues, cpufreq/cpu_cooling, the TI bandgap accessor API, and `thermal_hwmon.h`.

## Integration Points
TI descriptor files reference these functions as callbacks. The common bandgap driver calls those callbacks during probe, alert handling, and removal.

## Risks
`ti_thermal_remove_sensor()` unregisters only when `data->our_zone` is set, but `devm_thermal_of_zone_register()` creates managed zones; cleanup depends on devres. `ti_thermal_report_sensor_temperature()` assumes stored per-sensor data is valid. CPU cooling assumes CPU 0 policy represents the cooled domain for non-DT configurations.

## Test/Build Signals
Runtime signals include registered thermal zones, hwmon files, 250 ms update interval programming, alert-triggered thermal updates, optional PCB compensation, and CPU cooling registration on legacy non-DT setups.
