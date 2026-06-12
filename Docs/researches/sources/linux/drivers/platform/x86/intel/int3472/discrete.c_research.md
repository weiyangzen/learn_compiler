# Research: sources/linux/drivers/platform/x86/intel/int3472/discrete.c

## Purpose
This driver handles Windows-style INT3472 devices implemented as discrete GPIOs and power gates. It converts firmware GPIO resources and DSM type data into sensor GPIO mappings, clocks, regulators, and LED class devices.

## Important APIs/Data Structures
The file defines GPIO DSM GUID `79234640-9e10-4fea-a5c1-b5aa8b19756f`, sensor module DSM GUID, GPIO type/pin/active-value fields, `struct int3472_gpio_map`, and exported functions `int3472_discrete_parse_crs()` and `int3472_discrete_cleanup()`.

## Control Flow
Probe validates ACPI companion and `CLDB` control logic type 1, applies DMI quirks, allocates a flexible GPIO lookup table, finds the dependent sensor, then parses `_CRS` resources. Each GPIO resource is paired with a DSM entry, mapped to a con_id/polarity, and either added to the sensor lookup table or consumed to register a clock, regulator, or LED. After successful setup it clears ACPI dependencies.

## Dependencies
The driver depends on ACPI resource parsing, DSM evaluation, GPIO lookup tables/descriptors, DMI quirks, I2C sensor naming, INT3472 common helpers, and helper modules for clocks, regulators, and LEDs.

## Integration Points
It binds ACPI ID `INT3472` as platform driver `int3472-discrete`. It exports parse/cleanup in namespace `INTEL_INT3472_DISCRETE`, imports common helper namespace, and exposes resources to camera sensor drivers through standard GPIO, clock, regulator, and LED frameworks.

## Risks
Firmware DSM entries may be missing, mismatched, or use GPIO types that need board-specific remapping. Temporary lookup tables are used to obtain GPIO descriptors for framework-owned resources. Incorrect polarity or active-value interpretation can break sensor power sequencing. Unknown GPIO types are warned and skipped.

## Test/Build Signals
Runtime signals include logs for mapped GPIOs, registered clocks/regulators/LEDs, sensor driver probe after `acpi_dev_clear_dependencies()`, and no cleanup leaks on probe failure. Build requires the complete INT3472 discrete object group.
