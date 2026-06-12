# Research: sources/linux/drivers/acpi/acpica/rslist.c

## Purpose
`rslist.c` performs whole-list conversion between AML resource streams and internal aligned `struct acpi_resource` lists. It is the traversal layer that repeatedly applies the per-descriptor tables registered in `rsinfo.c`.

## Important APIs/Data Structures
- `acpi_rs_convert_aml_to_resources(...)`: AML-walk callback that decodes one descriptor into the next internal resource slot.
- `acpi_rs_convert_resources_to_aml(...)`: serializes an internal resource list into an AML stream.
- Uses `struct acpi_rsconvert_info *conversion_table` from `rsinfo.c`, `union aml_resource`, and `struct acpi_resource`.
- Serial-bus descriptors are dispatched through subtype tables instead of the primary resource-type table.

## Control Flow
- AML-to-resource conversion checks output alignment, determines whether the descriptor is a serial-bus subtype or a normal AML resource, looks up the conversion table, invokes `acpi_rs_convert_aml_to_resource`, validates returned length, then advances the destination pointer with `ACPI_NEXT_RESOURCE`.
- Resource-to-AML conversion loops until the computed AML buffer end, validates internal resource type and nonzero length, selects the proper conversion table, emits one AML descriptor with `acpi_rs_convert_resource_to_aml`, validates the produced AML descriptor, and stops when an `END_TAG` is serialized.
- If the list completes without an end tag, the function returns `AE_AML_NO_RESOURCE_END_TAG`.

## Dependencies
- Uses conversion tables and serial-bus subtype dispatch arrays from `rsinfo.c`.
- Calls the generic conversion engines in `rsmisc.c`.
- Uses AML validation helpers such as `acpi_ut_validate_resource` and descriptor helpers from ACPICA core headers.

## Integration Points
- `rscreate.c` uses both entry points when building caller-visible buffers.
- `rsutils.c` reaches the AML-to-resource path indirectly through method-evaluation helpers.
- `rscalc.c` must agree with this file on loop termination and per-descriptor size semantics.

## Risks
- Incorrect dispatch table indices or subtype values turn into `AE_AML_INVALID_RESOURCE_TYPE`.
- Zero resource lengths are treated as fatal to avoid infinite loops.
- The serializer trusts the caller-provided internal list to be well-formed enough to terminate with `END_TAG`.

## Test/Build Signals
- Built under `ACPI_RESOURCES` and emits resource debug traces with AML/internal lengths.
- No file-local tests exist; its correctness is observable through successful list walks, AML validation, and round-trip conversions.
