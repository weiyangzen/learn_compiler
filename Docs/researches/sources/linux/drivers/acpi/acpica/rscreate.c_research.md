# Research: sources/linux/drivers/acpi/acpica/rscreate.c

## Purpose
`rscreate.c` turns evaluated ACPI objects into consumable resource buffers and performs the reverse transformation when callers need AML for `_SRS`. It is the allocation and orchestration layer above raw conversion primitives.

## Important APIs/Data Structures
- `acpi_buffer_to_resource(...)`: convenience API that decodes a raw AML buffer into an allocated internal resource list.
- `acpi_rs_create_resource_list(...)`: converts an evaluated buffer object, typically from `_CRS` or `_PRS`, into a caller-supplied `struct acpi_buffer`.
- `acpi_rs_create_pci_routing_table(...)`: builds a `struct acpi_pci_routing_table` array from a package object.
- `acpi_rs_create_aml_resources(...)`: serializes an internal resource list into AML.
- Uses `union acpi_operand_object`, `struct acpi_buffer`, `struct acpi_resource`, and `struct acpi_pci_routing_table`.

## Control Flow
- All entry points first compute required output size via `rscalc.c`.
- Resource-list creation then calls `acpi_ut_initialize_buffer` and dispatches AML walking to `acpi_ut_walk_aml_resources` with `acpi_rs_convert_aml_to_resources`.
- PCI routing table creation validates each 4-element subpackage, checks types for address/pin/source/source_index, copies or resolves source names, aligns each entry to 64 bits, and advances through the destination buffer by the just-written element length.
- AML creation sizes the output stream, allocates/validates the caller buffer, then calls `acpi_rs_convert_resources_to_aml`.

## Dependencies
- Uses `acpi_rs_get_list_length`, `acpi_rs_get_aml_length`, and `acpi_rs_get_pci_routing_table_length` from `rscalc.c`.
- Uses `acpi_rs_convert_aml_to_resources` and `acpi_rs_convert_resources_to_aml` from `rslist.c`.
- Depends on ACPICA namespace/object helpers such as `acpi_ut_walk_aml_resources`, `acpi_ut_initialize_buffer`, and `acpi_ns_handle_to_pathname`.

## Integration Points
- `rsutils.c` calls these routines after evaluating `_CRS`, `_PRS`, `_AEI`, and `_PRT`.
- `rsxface.c` public APIs expose the results to ACPICA callers.
- `acpi_buffer_to_resource` is exported as a standalone symbol for other subsystems.

## Risks
- `_PRT` conversion is strict about package length and element types; firmware deviations fail fast.
- `acpi_buffer_to_resource` accepts missing `END_TAG` by normalizing `AE_AML_NO_RESOURCE_END_TAG` to success, which is convenient but less strict than the main list builder.
- Correct entry alignment is important for the PCI routing output path.

## Test/Build Signals
- Built in `ACPI_RESOURCES` and traces conversion sizes and buffers with `ACPI_DEBUG_PRINT`.
- Exports `acpi_buffer_to_resource`, indicating external consumers beyond the immediate resource manager path.
- No direct tests are embedded; signal quality comes from successful AML walk callbacks, buffer sizing, and package-type validation.
