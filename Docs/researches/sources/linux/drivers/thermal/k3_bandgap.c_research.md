# Research: sources/linux/drivers/thermal/k3_bandgap.c

## Purpose
`k3_bandgap.c` implements the TI K3 AM654 VTM bandgap thermal sensor driver. It discovers the number of VTM temperature sensors, enables each sensor, converts raw ADC codes to millidegree Celsius values through a fixed lookup table, and registers each sensor as a thermal OF zone with optional hwmon exposure.

## Important APIs and Data Structures
`struct k3_bandgap` stores the VTM MMIO base. `struct k3_thermal_data` binds a thermal zone to one sensor's control and status offsets. `k3_adc_to_temp[]` maps ADC codes 540 through 944 to temperatures. The thermal zone operation is `k3_thermal_get_temp()`, backed by `k3_bgp_read_temp()` and the errata helper `vtm_get_best_value()`.

## Control Flow
Probe maps the VTM resource, enables runtime PM, reads the sensor count from `K3_VTM_DEVINFO_PWR0_OFFSET`, allocates per-sensor state, programs each sensor's control register, and registers thermal zones by numeric sensor ID. Temperature reads sample the same status register three times, average the closest pair to work around AM654 PG1.0 variation, validate the ADC range, and index the conversion table. Remove drops the runtime PM reference and disables runtime PM.

## Dependencies
The driver depends on platform device resources, MMIO accessors, runtime PM, OF thermal zone registration, and `thermal_hwmon.h` helpers. Its binding is selected by the OF compatible `ti,am654-vtm`.

## Integration Points
Device tree thermal zones reference sensor IDs registered through `devm_thermal_of_zone_register()`. The thermal framework calls `.get_temp`, and `devm_thermal_add_hwmon_sysfs()` exposes readings through hwmon where available. Runtime PM must power the VTM before register access.

## Risks
The lookup table size is safety critical because raw ADC values are used as direct indices. Sensor count is trusted from hardware and drives allocation and register iteration. The three-read errata workaround reduces noise but does not reject unstable readings unless the selected ADC code is out of the table range. Error paths must balance runtime PM references to avoid leaving the VTM powered.

## Test and Build Signals
Build coverage comes from compiling the TI K3 thermal driver with thermal OF and runtime PM support. Runtime success is visible as thermal zones for each VTM sensor, hwmon entries, and valid temperatures in the table range. Useful failure signals include `thermal zone device is NULL`, `-EINVAL` from table/range checks, and runtime PM probe failures.
