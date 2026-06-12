# Research: sources/linux/drivers/acpi/acpica/utresrc.c

## Purpose
This file implements ACPICA's raw AML resource-template walking and validation helpers. It is the core utility layer that checks descriptor structure, computes lengths, locates end tags, and feeds per-descriptor callbacks.

## Important APIs/Data Structures
Key exported data are `acpi_gbl_resource_aml_sizes[]` and `acpi_gbl_resource_aml_serial_bus_sizes[]`, which encode expected descriptor sizes. Main functions are `acpi_ut_walk_aml_resources()`, `acpi_ut_validate_resource()`, `acpi_ut_get_resource_type()`, `acpi_ut_get_resource_length()`, `acpi_ut_get_resource_header_length()`, `acpi_ut_get_descriptor_length()`, and `acpi_ut_get_resource_end_tag()`.

## Control Flow
`acpi_ut_walk_aml_resources()` iterates bytewise through a raw AML resource buffer until it reaches the declared end, validating each descriptor before optionally invoking a callback with descriptor pointer, length, offset, and resource index. Validation decodes large versus small descriptor formats, rejects unsupported resource types, enforces fixed versus variable length rules from `acpi_gbl_resource_types[]`, performs extra checks for serial-bus descriptors, and terminates successfully only when an end-tag descriptor is found.

## Dependencies
The module depends on resource-layout definitions from `acresrc.h`, ACPICA pointer/byte-access macros, and caller-provided callbacks. Optional diagnostic logging uses the current walk state to decide whether to emit detailed firmware errors.

## Integration Points
Higher-level resource conversion and namespace/resource-method handling code use this file to safely traverse AML resource templates before converting them into internal or external forms. The end-tag locator is also a utility for buffer objects that hold resource templates.

## Risks
This file is on the boundary between untrusted firmware-provided AML bytes and internal ACPICA consumers, so off-by-one or validation bugs would be high impact. The logic intentionally tolerates some real-world firmware behavior, such as nonzero end-tag checksum bytes, so changes must preserve that compatibility envelope.

## Test/Build Signals
Strong signals include correct rejection of bad descriptor types, mismatched fixed lengths, undersized variable lengths, truncated end tags, and unsupported serial-bus type codes. Positive tests should cover both small and large descriptors, valid end-tag discovery, and callback traversal over mixed resource lists.
