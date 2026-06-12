# Research: sources/linux/drivers/acpi/acpi_adxl.c

## Purpose
This file provides an ACPI DSM-based address translation service named ADXL. It lets kernel consumers ask firmware to decode a system physical address into platform-specific memory topology components.

## Important APIs/Data Structures
Global state includes the ACPI handle for `\\_SB.ADXL`, the ADXL GUID, `adxl_count`, and the NULL-terminated `adxl_component_names` array. Exported APIs are `adxl_get_component_names()` and `adxl_decode()`. Internal helper `adxl_dsm()` wraps `_DSM` invocation and validates the returned package format.

## Control Flow
`adxl_init()` runs at `subsys_initcall` time. It looks up `\\_SB.ADXL`, requires a `_DSM` method supporting both "get addr params" and "forward translate", then fetches the component-name package. It rejects unreasonable firmware claims above `ADXL_MAX_COMPONENTS`, allocates the name pointer array, and records the string pointers from the ACPI package. At runtime, `adxl_decode()` packages the input address into a `_DSM` call, verifies the returned component count matches `adxl_count`, and copies integer component values into the caller-supplied array.

## Dependencies
The file depends on ACPI DSM helpers, GUID handling, and the `linux/adxl.h` consumer-facing interface.

## Integration Points
Other kernel code can use `adxl_get_component_names()` to discover the meaning/order of components and `adxl_decode()` to populate values for a specific address. Integration is firmware-defined: without `\\_SB.ADXL` and the required DSM functions, the service is absent.

## Risks
The implementation keeps direct pointers to strings owned by the ACPI package returned during init; that assumes those pointers remain valid for the lifetime of the module state. Firmware format validation is present but still trusts integer element typing in the decode response path. If firmware returns inconsistent counts, callers receive `-EINVAL`.

## Test/Build Signals
Build is gated by `CONFIG_ACPI_ADXL` and the object is wired from `Makefile` as `acpi_adxl.o`. Runtime verification requires firmware exposing `\\_SB.ADXL` with the documented DSM GUID and functions, plus successful decode calls producing arrays aligned with the exported component-name list.
