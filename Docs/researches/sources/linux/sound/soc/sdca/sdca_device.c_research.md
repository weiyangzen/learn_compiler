# Research: sources/linux/sound/soc/sdca/sdca_device.c

## Purpose
This file provides SDCA device-level discovery helpers and quirk matching. It reads SDCA interface revision data, locates the ACPI SWFT firmware table, and handles known vendor/platform quirks.

## Important APIs/Data Structures
Exported APIs are `sdca_lookup_interface_revision()`, `sdca_lookup_swft()`, and `sdca_device_quirk_match()`. Quirk helpers recognize Realtek RT712/713/716/717 VB behavior and a Dell/Cirrus skip-function-type-patching case.

## Control Flow
`sdca_lookup_interface_revision()` reads `mipi-sdw-sdca-interface-revision` from the SoundWire device fwnode. `sdca_lookup_swft()` calls `acpi_get_table(ACPI_SIG_SWFT)` and registers a devm cleanup action to release it. `sdca_device_quirk_match()` dispatches enum values to private matchers using interface revision, SoundWire IDs, parsed function types, DMI vendor/SKU, and part IDs.

## Dependencies
It depends on ACPI, DMI, fwnode properties, SoundWire slave metadata, and SDCA function descriptors.

## Integration Points
`sdca_functions.c` uses quirk matching while patching early SDCA function type numbers. `sdca_fdl.c` later consumes the SWFT table saved in `slave->sdca_data.swft`.

## Risks
Quirk matching depends on exact DMI strings and IDs. `sdca_lookup_swft()` stores a global ACPI table pointer on the device data; lifetime depends on the devm cleanup action being correctly registered.

## Test/Build Signals
Build requires ACPI and DMI. Runtime signals include interface revision values in parsed devices, SWFT availability messages, and correct function type behavior on old revisions and listed Dell SKUs.
