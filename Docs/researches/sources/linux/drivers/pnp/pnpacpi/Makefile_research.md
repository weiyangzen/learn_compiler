# Research: sources/linux/drivers/pnp/pnpacpi/Makefile

## Purpose
This Makefile builds the ACPI PNP backend composite object.

## Important APIs/data structures
`obj-y += pnp.o` creates the object and `pnp-y := core.o rsparser.o` includes ACPI enumeration/protocol logic and resource parsing/encoding.

## Control flow
When the top-level PNP Makefile enters this directory, both ACPI core and resource parser are built into the backend object.

## Dependencies
Selection depends on `CONFIG_PNPACPI`, which defaults from PNP and ACPI support.

## Integration points
The resulting object registers `pnpacpi_protocol`, enumerates ACPI PNP devices, and converts ACPI resources to/from PNP resources.

## Risks
Both files are required: core calls parser/encoder functions declared in `pnpacpi.h`. Omitting either object causes unresolved symbols or a backend unable to configure resources.

## Test/build signals
PNPACPI builds should produce `drivers/pnp/pnpacpi/pnp.o` from `core.o` and `rsparser.o`.
