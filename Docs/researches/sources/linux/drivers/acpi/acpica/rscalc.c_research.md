# Research: sources/linux/drivers/acpi/acpica/rscalc.c

## Purpose
`rscalc.c` computes buffer sizes needed before converting between AML resource byte streams, internal `struct acpi_resource` lists, and PCI routing tables. It is the sizing layer that lets callers allocate exact output buffers before any copy or decode work happens.

## Important APIs/Data Structures
- `acpi_rs_get_aml_length(...)`: walks an internal resource list and computes the AML stream length needed for serialization.
- `acpi_rs_get_list_length(...)`: walks an AML resource stream and computes the aligned in-memory list size needed for decoded resources.
- `acpi_rs_get_pci_routing_table_length(...)`: sizes a `struct acpi_pci_routing_table` array from a package object.
- Helpers `acpi_rs_count_set_bits`, `acpi_rs_struct_option_length`, and `acpi_rs_stream_option_length` handle bitmask cardinality and optional string sizing.
- Global size tables from `rsinfo.c` drive most base-size lookups: `acpi_gbl_aml_resource_sizes`, `acpi_gbl_resource_struct_sizes`, and the serial-bus variants.

## Control Flow
- `acpi_rs_get_aml_length` iterates over internal descriptors until `END_TAG`, validates type and nonzero length, looks up a base AML size, then adds type-specific variable data such as IRQ shortening, vendor payload bytes, optional resource-source strings, pin tables, GPIO vendor data, and serial-bus extras.
- `acpi_rs_get_list_length` iterates through raw AML descriptors, validates each with `acpi_ut_validate_resource`, derives descriptor length/header length, and adds extra decoded storage for bitmask expansion, vendor data, optional strings, interrupt arrays, GPIO/pin variable payloads, and serial-bus payloads.
- `acpi_rs_get_pci_routing_table_length` walks package elements, validates subpackages, finds whether the source field is a string, reference, or null/integer, adds string/path storage, rounds each element to 64-bit alignment, and appends a terminating empty entry.

## Dependencies
- Includes `acnamesp.h` because PCI routing table sizing may need `acpi_ns_get_pathname_length`.
- Uses external helpers `acpi_ut_validate_resource`, `acpi_ut_get_resource_type`, `acpi_ut_get_resource_length`, `acpi_ut_get_resource_header_length`, and `acpi_ut_get_descriptor_length`.
- Consumes global dispatch sizing arrays from `rsinfo.c`.

## Integration Points
- `rscreate.c` depends on these functions before allocating conversion buffers.
- `rslist.c` relies on the exact sizes this file computes to bound stream/list conversion loops.
- Public APIs in `rsxface.c` inherit buffer-overflow behavior and allocation sizing from this layer.

## Risks
- The code assumes descriptor-specific variable-length fields are internally consistent; malformed offsets or counts can skew size calculations before actual conversion.
- Many branches encode ACPI format details directly; adding new resource types requires coordinated updates to the size switch statements.
- Failure to find `END_TAG` is treated as a hard format error for list/stream conversions.

## Test/Build Signals
- Built under `ACPI_RESOURCES` with standard ACPICA tracing and debug prints.
- No local tests exist; practical validation depends on round-trip conversion, malformed-resource rejection, and `_PRT` package parsing scenarios.
- Debug output includes type and computed size summaries, which is a useful runtime signal when conversion lengths diverge.
