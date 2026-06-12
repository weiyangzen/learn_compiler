# Research: sources/linux/drivers/acpi/acpica/rsinfo.c

## Purpose
`rsinfo.c` is the registry for ACPICA resource conversion and dump metadata. It ties resource type IDs and AML descriptor IDs to the correct conversion tables, dump tables, and base-size arrays.

## Important APIs/Data Structures
- `acpi_gbl_set_resource_dispatch[]`: internal-resource-type to AML conversion table map.
- `acpi_gbl_get_resource_dispatch[]`: AML descriptor index to AML-to-resource conversion table map.
- `acpi_gbl_convert_resource_serial_bus_dispatch[]`: subtype dispatch for serial-bus resources.
- `acpi_gbl_dump_resource_dispatch[]` and `acpi_gbl_dump_serial_bus_dispatch[]`: dump-table registries.
- Size arrays `acpi_gbl_aml_resource_sizes`, `acpi_gbl_resource_struct_sizes`, `acpi_gbl_aml_resource_serial_bus_sizes`, and `acpi_gbl_resource_struct_serial_bus_sizes`.

## Control Flow
- The file itself has no runtime algorithms beyond static table initialization.
- Other modules index these arrays by `acpi_resource_type`, AML small/large descriptor number, or serial-bus subtype to locate the proper table.
- `rscalc.c` uses the size arrays to compute required buffer lengths.
- `rslist.c` selects conversion tables from these dispatch arrays during list/stream traversal.

## Dependencies
- References conversion tables defined in `rsirq.c`, `rsio.c`, `rsmemory.c`, `rsaddr.c`, and `rsserial.c`.
- References dump tables defined in `rsdumpinfo.c`.
- Relies on ACPICA struct sizes from `acresrc.h`.

## Integration Points
- This file is the central coordination point for nearly every other resource-manager file in the subset.
- Adding or removing resource support requires edits here plus the underlying conversion/dump implementation file.
- Public interfaces in `rsxface.c` are indirectly limited by what this registry exposes.

## Risks
- Dispatch-array ordering must exactly match ACPICA enum and AML descriptor numbering.
- Missing or `NULL` entries produce runtime “unsupported resource descriptor” failures elsewhere.
- Size-array mismatches can corrupt buffer sizing even if conversion code is otherwise correct.

## Test/Build Signals
- Dump dispatch tables are only present under the same debug/disassembler guards used by `rsdumpinfo.c`.
- The file has no direct tracing or tests; failures surface as wrong dispatch selection, bad sizes, or unsupported-type errors in downstream code.
