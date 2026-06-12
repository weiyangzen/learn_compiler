# Research: sources/linux/drivers/platform/x86/intel/int3472/common.c

## Purpose
This shared helper library provides ACPI buffer parsing and sensor lookup utilities for INT3472 drivers.

## Important APIs/Data Structures
`skl_int3472_get_acpi_buffer()` evaluates an ACPI object by name and returns a buffer object. `skl_int3472_fill_cldb()` reads the `CLDB` buffer into `struct int3472_cldb`. `skl_int3472_get_sensor_adev_and_name()` finds the first dependent sensor ACPI device and formats its I2C device name.

## Control Flow
Helpers evaluate ACPI data, validate object type and size, copy or format results, and return references or errors. Sensor lookup transfers the ACPI device reference to the caller only when requested and successful.

## Dependencies
The file depends on ACPI device relationships, ACPI object allocation, platform-data definitions in `linux/platform_data/x86/int3472.h`, and devm string allocation.

## Integration Points
Symbols are exported in namespace `INTEL_INT3472` for the discrete and TPS68470 INT3472 drivers. They provide the common interpretation of `CLDB` and dependent sensor naming.

## Risks
`CLDB` buffers larger than the destination are rejected, while shorter buffers are copied as-is, leaving caller-provided initialization important. A device with no ACPI consumer cannot be wired to sensor resources.

## Test/Build Signals
Runtime signals include successful `CLDB` parsing and sensor names like `i2c-<ACPI name>`. Build signals include namespace exports resolving in both INT3472 consumers.
