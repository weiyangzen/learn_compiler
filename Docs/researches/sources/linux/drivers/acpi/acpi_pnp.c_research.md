# Research: sources/linux/drivers/acpi/acpi_pnp.c

## Purpose
This file provides ACPI support for the legacy PNP bus type by recognizing a large curated set of PNP-style ACPI IDs and tagging matching ACPI devices with a dedicated scan handler.

## Important APIs/Data Structures
The dominant data structure is the large static `acpi_pnp_device_ids[]` table of recognized IDs. Matching logic is implemented by `matching_id()` and `acpi_pnp_match()`. The scan handler is `acpi_pnp_handler`, with trivial `acpi_pnp_attach()`. Exported `acpi_is_pnp_device()` tests whether a given `acpi_device` is currently owned by this handler.

## Control Flow
`acpi_pnp_init()` registers the scan handler with ACPI core. During enumeration, `acpi_pnp_match()` walks the ID table and uses `matching_id()` to compare vendor prefixes literally and hexadecimal suffixes case-insensitively, allowing `X` wildcards in the table. A successful match lets ACPI core attach the handler; attach itself simply returns true, so this file mostly classifies rather than instantiates. `acpi_is_pnp_device()` later checks `adev->handler` against the handler singleton.

## Dependencies
The file depends on ACPI scan-handler infrastructure and generic character helpers from `<linux/ctype.h>`.

## Integration Points
Its integration point is ACPI device classification during scan. Other code can query `acpi_is_pnp_device()` to distinguish PNP-owned ACPI nodes from devices claimed by other handlers.

## Risks
The huge static ID table is policy-heavy; accidental additions or removals can affect device ownership across many subsystems. Because attach does not create devices itself, correctness depends on other PNP infrastructure noticing the classification. Matching requires exact string length and three-character prefix equality before hex/wildcard matching.

## Test/Build Signals
This file is built into core ACPI via `acpi-y += acpi_pnp.o`. Runtime checks include expected handler ownership for known PNP IDs, correct wildcard matching, and `acpi_is_pnp_device()` returning stable results after enumeration.
