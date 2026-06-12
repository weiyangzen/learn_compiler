# Research: sources/linux/include/linux/efi-bgrt.h

## Purpose
This header declares EFI Boot Graphics Resource Table initialization and exported BGRT image metadata.

## Important APIs/data structures
- `efi_bgrt_init()` initializes BGRT handling from an ACPI BGRT table.
- `acpi_parse_bgrt()` parses the ACPI table during initialization when enabled.
- `bgrt_image_size` and `bgrt_tab` expose parsed BGRT image size and table data.
- In disabled configs, inline stubs do nothing or return `0`.

## Control flow
ACPI table parsing calls `acpi_parse_bgrt()`, which feeds BGRT data into `efi_bgrt_init()`. Later firmware/sysfs paths can use the exported table and image size. If the feature is disabled, parsing succeeds as a no-op.

## Dependencies
The header depends on ACPI table types and configuration that controls whether real declarations or stubs are used.

## Integration points
It integrates EFI firmware boot logo metadata from ACPI BGRT with kernel firmware exposure.

## Risks
Firmware-provided BGRT data can be malformed or point to invalid image data; the implementation must validate it. Stubbed success can hide feature absence unless callers check configuration or exported state.

## Test/build signals
Build coverage comes from EFI/ACPI firmware code in enabled and disabled configs. Runtime signals include parsed BGRT table data, nonzero image size when firmware provides a logo, and harmless no-op behavior without support.
