# Research: sources/linux/drivers/thermal/intel/int340x_thermal/acpi_thermal_rel.c

## Purpose
This file parses ACPI thermal relationship tables and exposes them through both exported kernel helpers and a misc character device for user space.

## Important APIs/Data Structures
Exported helpers are `acpi_parse_trt()`, `acpi_parse_art()`, `acpi_thermal_rel_misc_device_add()`, and `acpi_thermal_rel_misc_device_remove()`. The misc device is named `"acpi_thermal_rel"` and implements open, release, and ioctl operations. Parsed structures are declared in `acpi_thermal_rel.h`.

## Control Flow
`acpi_parse_trt()` and `acpi_parse_art()` evaluate `_TRT` and `_ART`, validate package shape, extract package elements, and optionally fetch referenced ACPI devices. `acpi_parse_psvt()` handles `PSVT` with integer or string control knobs. Ioctl handlers first query counts/lengths or fill user buffers with device-name-based copies of ART/TRT/PSVT data.

## Dependencies
The file depends on ACPI evaluation/extraction helpers, miscdevice and file operations, user-copy APIs, spinlocks, exported symbols, and the local relationship header.

## Integration Points
`int3400_thermal.c` registers the misc device for the INT3400 ACPI handle. Other INT340x components can call the exported ART/TRT parsers.

## Risks
ACPI package formats are firmware-defined and can be malformed. User-buffer copying must preserve sizes and avoid stale allocations. The misc device uses global handle/state, so it effectively represents one active INT3400 relationship source.

## Test/Build Signals
Build with `CONFIG_ACPI_THERMAL_REL`. Runtime signals include successful `/dev/acpi_thermal_rel` registration, correct ioctl counts/lengths for firmware tables, and graceful `-ENODEV`/ACPI failure behavior when tables are absent.
