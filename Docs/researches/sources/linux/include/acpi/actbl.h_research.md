# Research: sources/linux/include/acpi/actbl.h

## Purpose
`actbl.h` defines the fundamental ACPI table layouts directly consumed by ACPICA, including RSDP, RSDT/XSDT, FACS, FADT, the generic ACPI table header, Generic Address Structure, and internal table descriptors. It also pulls in additional table definition headers.

## Important APIs/data structures
Important signatures include `ACPI_SIG_DSDT`, `ACPI_SIG_FADT`, `ACPI_SIG_FACS`, `ACPI_SIG_RSDP`, `ACPI_SIG_RSDT`, `ACPI_SIG_XSDT`, and `ACPI_SIG_SSDT`. Key structs are `struct acpi_table_header`, `struct acpi_generic_address`, `struct acpi_table_rsdp`, `struct acpi_table_rsdt`, `struct acpi_table_xsdt`, `struct acpi_table_facs`, `struct acpi_table_fadt`, `union acpi_name_union`, and `struct acpi_table_desc`. It also defines FACS flags, FADT boot/feature flags, preferred PM profiles, table origin flags, validation-count limits, and FADT size/version macros.

## Control flow
There is no local executable flow. ACPICA table code scans for RSDP, follows RSDT/XSDT entries, validates headers/checksums, maps FADT/FACS/DSDT/SSDT data, fills `struct acpi_table_desc`, and uses FADT flags/GAS fields to configure hardware and sleep behavior.

## Dependencies
The file depends on ACPICA fixed-width types, name/table-size constants, packing support, and offset macros. It includes `actbl1.h`, `actbl2.h`, and `actbl3.h` after defining the common table foundation they require.

## Integration points
`acpixf.h` exposes table APIs around these structs, and Linux ACPI code uses `acpi_gbl_FADT`, FADT flags, GAS registers, and table signatures for platform policy. Sleep/wake, fixed events, GPEs, reset, table override, and table validation all depend on these layouts.

## Risks
Every struct here mirrors firmware binary data, so padding, field sizes, and packing cannot drift. The FADT length macros intentionally infer version by size because firmware revisions can lie; changing them can break real machines. Mismanaging table validation counts can unmap tables too early or leak mappings.

## Test/build signals
Build signals include successful compilation of table consumers across architectures. Runtime signals include correct RSDP discovery, table checksum validation, FADT/FACS parsing, DSDT/SSDT loading, GAS register access, and sleep/reset behavior on systems with different FADT revisions.
