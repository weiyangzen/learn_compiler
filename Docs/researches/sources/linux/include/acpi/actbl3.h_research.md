# Research: sources/linux/include/acpi/actbl3.h

## Purpose
Provides additional ACPICA ACPI table definitions for tables mainly consumed by operating-system drivers and tooling rather than by the ACPICA interpreter itself.

## Important APIs/Data Structures
Defines signatures and packed structures for SLIC, SLIT, SPCR, SPMI, SRAT, STAO, TCPA, TPM2, UEFI, VIOT, WAET, WDAT, WDDT, WDRT, WPBT, WSMT, XENV, and intermediate AML headers. Important structures include `acpi_table_slit`, `acpi_table_spcr`, `acpi_table_srat`, and SRAT affinity subtables.

## Control Flow
No functions execute here. Consumers select a table by signature, cast the common header to the matching packed structure, and iterate subtables using length fields in `struct acpi_subtable_header`.

## Dependencies
Depends on ACPICA base types and table header definitions included before this file. It uses `#pragma pack(1)` to keep firmware layout exact.

## Integration Points
Feeds NUMA topology, serial console discovery, TPM setup, watchdog handling, virtualization I/O translation, SMM mitigation reporting, and firmware/table disassembler code.

## Risks
ABI drift is the main risk: any change to packed layouts can break firmware parsing. SRAT/SLIT entries are variable-size or matrix-shaped, so users must validate table length and revision before consuming entries.

## Test/Build Signals
Build signal is successful inclusion in ACPI-enabled drivers and tools. Runtime signal is correct table signature matching and sane decoded values for NUMA, console, TPM, and watchdog paths during boot.
