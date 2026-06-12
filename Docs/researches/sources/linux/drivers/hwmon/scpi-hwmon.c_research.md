# Research: sources/linux/drivers/hwmon/scpi-hwmon.c

## Purpose
This platform driver exposes ARM SCPI sensor readings through hwmon sysfs files and registers SCPI temperature sensors with the thermal framework when referenced by device tree.

## Important APIs/Data Structures
- `struct sensor_data` stores SCPI sensor metadata, scale, generated input/label attributes, and generated attribute names.
- `struct scpi_sensors` stores SCPI ops, sensor data array, attribute list/group, and thermal-zone list head.
- `scpi_scale[]` and `gxbb_scpi_scale[]` define firmware-specific scaling bases.
- `scpi_scale_reading()` converts sensor values into hwmon units.

## Control Flow
Probe obtains global SCPI ops, queries sensor count, allocates sensor data and dynamic sysfs attribute arrays, chooses scale table from OF match data, and iterates all sensors. Supported sensor classes get generated `tempN`, `inN`, `currN`, `powerN`, or `energyN` input/label files. The driver registers one hwmon device with the generated groups. It then attempts thermal-zone registration for temperature sensors by SCPI sensor ID, ignoring zones that are not described.

## Dependencies
Dependencies include platform devices, OF matching, SCPI protocol API, hwmon group registration, thermal framework, and dynamic sysfs attributes.

## Integration Points
Device tree compatible strings select generic ARM SCPI scaling or Amlogic GXBB temperature scaling. Hwmon reads call `scpi_ops->sensor_get_value()`. Thermal reads use the same sensor value and scaling path.

## Risks
The second thermal registration loop iterates `nr_sensors` over `scpi_sensors->data`, but unsupported classes were skipped without incrementing `idx`; this means entries beyond supported sensor count may be uninitialized. Dynamic attribute generation must keep names alive in `sensor_data`. Temperature values are printed as signed based on observation rather than SCPI spec clarity.

## Test/Build Signals
Build should include SCPI protocol and OF support. Runtime tests should cover both scale tables, mixed supported/unsupported sensor classes, generated sysfs names, signed negative temperature display, thermal-zone registration, and SCPI operation failures.
