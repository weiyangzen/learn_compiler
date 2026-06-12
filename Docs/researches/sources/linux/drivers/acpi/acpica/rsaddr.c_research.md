# Research: sources/linux/drivers/acpi/acpica/rsaddr.c

## Purpose
`rsaddr.c` defines the conversion tables and shared helpers for ACPI address resource descriptors. It covers 16-bit, 32-bit, 64-bit, and extended 64-bit address resources and centralizes the common flag handling used by those descriptor families.

## Important APIs/Data Structures
- `acpi_rs_convert_address16`, `acpi_rs_convert_address32`, `acpi_rs_convert_address64`, `acpi_rs_convert_ext_address64`: `struct acpi_rsconvert_info` tables consumed by the generic converters in `rsmisc.c`.
- `acpi_rs_get_address_common(struct acpi_resource *resource, union aml_resource *aml)`: decodes shared address fields and validates AML `resource_type`.
- `acpi_rs_set_address_common(union aml_resource *aml, struct acpi_resource *resource)`: emits shared address flags back into AML.
- Private conversion tables `acpi_rs_convert_general_flags`, `acpi_rs_convert_mem_flags`, and `acpi_rs_convert_io_flags` describe how generic, memory-specific, and I/O-specific flag bits are packed.
- The file relies on `struct acpi_resource_*` and `struct aml_resource_*` layout compatibility through `ACPI_RS_OFFSET` and `AML_OFFSET`.

## Control Flow
- Table-driven conversion is the primary model. The generic engines in `rsmisc.c` walk the arrays defined here.
- `acpi_rs_get_address_common` first rejects unsupported AML `resource_type` values, then runs the generic flag table, then dispatches to memory flags, I/O flags, or a raw `type_specific` byte copy for everything else.
- `acpi_rs_set_address_common` mirrors the same branch structure in the reverse direction.
- Extended address descriptors add an explicit `revision_ID` move plus six contiguous 64-bit fields.

## Dependencies
- Includes `accommon.h` and `acresrc.h` for ACPICA macros, AML/resource structs, and conversion opcodes.
- Calls `acpi_rs_convert_aml_to_resource` and `acpi_rs_convert_resource_to_aml` from `rsmisc.c`.
- Its tables are referenced from the global dispatch arrays in `rsinfo.c`.

## Integration Points
- `rslist.c` and `rscreate.c` reach this logic indirectly through the generic list/stream conversion path.
- `rsdump.c`/`rsdumpinfo.c` consume the same resource layouts when rendering decoded address descriptors.
- `rsxface.c` uses the resulting internal address structs via `acpi_resource_to_address64`.

## Risks
- The AML `resource_type` validation is selective; new spec values would need explicit handling here or they will be rejected.
- Correctness depends on the table offsets matching struct layouts exactly.
- Generic resource types bypass detailed decoding and copy a raw `type_specific` byte, so semantic validation is intentionally thin.

## Test/Build Signals
- Built as part of `ACPI_RESOURCES` and registered with `ACPI_MODULE_NAME("rsaddr")`.
- No standalone tests appear in the file; confidence comes from end-to-end resource conversion paths.
- The code is table-driven and low-branch, which reduces duplicated logic but makes regressions likely to surface only when specific descriptor variants are exercised.
