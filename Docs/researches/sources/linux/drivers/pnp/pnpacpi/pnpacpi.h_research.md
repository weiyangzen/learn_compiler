# Research: sources/linux/drivers/pnp/pnpacpi/pnpacpi.h

## Purpose
This private header shares ACPI PNP resource parser and encoder APIs between the ACPI PNP core and resource parser.

## Important APIs/data structures
It declares `pnpacpi_parse_allocated_resource()`, `pnpacpi_parse_resource_option_data()`, `pnpacpi_encode_resources()`, and `pnpacpi_build_resource_template()`. It includes `<linux/acpi.h>` and `<linux/pnp.h>`.

## Control flow
There is no executable control flow. The declarations let `core.c` call `_CRS`, `_PRS`, and `_SRS` conversion routines implemented in `rsparser.c`.

## Dependencies
The header depends on ACPI and PNP core type definitions such as `struct pnp_dev` and `struct acpi_buffer`.

## Integration points
Only the pnpacpi backend should include this header. It forms the local contract between enumeration/power code and resource conversion code.

## Risks
Signature changes must be kept synchronized across `core.c` and `rsparser.c`; stale declarations would produce build failures or incorrect resource conversion.

## Test/build signals
A PNPACPI build should compile both source files against these declarations without warnings about missing prototypes.
