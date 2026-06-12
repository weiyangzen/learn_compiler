# Research: sources/linux/drivers/acpi/acpica/rsdump.c

## Purpose
`rsdump.c` is ACPICA debugger support for printing decoded resource descriptors and PCI IRQ routing entries. It does not participate in resource conversion itself; it formats already-decoded structures for human inspection.

## Important APIs/Data Structures
- `acpi_rs_dump_resource_list(struct acpi_resource *resource_list)`: iterates a decoded resource template and dispatches each descriptor to a dump table.
- `acpi_rs_dump_irq_list(u8 *route_table)`: prints `struct acpi_pci_routing_table` entries.
- `acpi_rs_dump_descriptor(...)`: generic interpreter for `struct acpi_rsdump_info` tables from `rsdumpinfo.c`.
- Helper formatters: `acpi_rs_out_string`, `acpi_rs_out_integer8/16/32/64`, list dump helpers, `acpi_rs_dump_resource_source`, `acpi_rs_dump_resource_label`, and `acpi_rs_dump_address_common`.

## Control Flow
- When `ACPI_DEBUGGER` is enabled, `acpi_rs_dump_resource_list` checks debug-level gating, validates each descriptor type and length, selects either the standard or serial-bus dump table, prints, then advances with `ACPI_NEXT_RESOURCE` until `END_TAG`.
- `acpi_rs_dump_descriptor` walks a table-driven script where each opcode means “print field as integer/string/flag/list” or invoke shared address/resource-source handlers.
- Resource-source and label dumps suppress missing values cleanly by printing placeholder text or returning early.
- Address dumping first decodes the resource subtype, then emits generic address flags.

## Dependencies
- Relies on dump tables defined in `rsdumpinfo.c` and dispatch arrays in `rsinfo.c`.
- Uses `acpi_os_printf` and ACPICA debug-level macros from `accommon.h`.
- Depends on internal resource struct layout but does not call the conversion engine.

## Integration Points
- Consumes the same internal `struct acpi_resource` and `struct acpi_pci_routing_table` objects produced by `rscreate.c` and `rslist.c`.
- Useful for diagnosing issues in table-driven conversions from `rsmisc.c` and descriptor metadata from `rsinfo.c`.

## Risks
- Table-driven dumping assumes the metadata in `rsdumpinfo.c` stays synchronized with structure layouts.
- Invalid descriptor lengths or types stop iteration early to avoid infinite loops or bogus output.
- Most functionality is compiled away unless debugger/debug output support is enabled.

## Test/Build Signals
- Main entry points are guarded by `#ifdef ACPI_DEBUGGER`.
- The file uses `ACPI_IS_DEBUG_ENABLED` runtime gating, so successful printing depends on both build flags and debug level.
- No unit tests exist; runtime usefulness is primarily diagnostic.
