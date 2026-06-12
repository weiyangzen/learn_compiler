# Research: sources/linux/drivers/acpi/acpica/rsmemory.c

## Purpose
`rsmemory.c` defines conversion tables for memory resource descriptors and vendor-defined resources. It covers 24-bit memory ranges, 32-bit memory ranges, fixed 32-bit memory, and small/large vendor payload descriptors.

## Important APIs/Data Structures
- `acpi_rs_convert_memory24`, `acpi_rs_convert_memory32`, `acpi_rs_convert_fixed_memory32`: bidirectional memory descriptor tables.
- `acpi_rs_get_vendor_small`, `acpi_rs_get_vendor_large`, `acpi_rs_set_vendor`: vendor resource tables.
- Uses `struct acpi_rsconvert_info` plus resource structs such as `struct acpi_resource_memory24`, `struct acpi_resource_memory32`, `struct acpi_resource_fixed_memory32`, and `struct acpi_resource_vendor`.

## Control Flow
- The memory descriptor tables are straightforward: initialize source/target types, copy the write-protect bit, then bulk-move contiguous address fields.
- Vendor decode tables treat the AML resource length as payload size and copy bytes after either the small or large resource header.
- `acpi_rs_set_vendor` starts with the small vendor form, copies length and data, exits early if the payload is 7 bytes or less, and otherwise reinitializes the AML descriptor as a large vendor resource and repeats the copy.

## Dependencies
- Consumed by `rsinfo.c` dispatch arrays and by the generic conversion engine in `rsmisc.c`.
- Size behavior is mirrored in `rscalc.c`, which decides when vendor resources need the large form.
- Debug descriptions for these layouts live in `rsdumpinfo.c`.

## Integration Points
- Public resource retrieval in `rsxface.c` can expose vendor descriptors and later match typed vendor UUIDs.
- `rscreate.c` and `rslist.c` use these tables during bulk list conversion.

## Risks
- Vendor descriptor handling depends on the 7-byte cutoff between small and large AML forms; that convention must stay synchronized with sizing logic.
- Vendor payload bytes are opaque and largely unvalidated.
- Offset/size mistakes would affect raw payload copying directly.

## Test/Build Signals
- Built unconditionally in the ACPICA resource manager.
- No explicit tests; signal comes from successful vendor round-trip conversion and correct descriptor-size selection near the 7-byte boundary.
