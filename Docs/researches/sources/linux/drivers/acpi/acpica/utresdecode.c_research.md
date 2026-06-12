# Research: sources/linux/drivers/acpi/acpica/utresdecode.c

## Purpose
This file is a string-table repository for decoding AML resource descriptor fields into human-readable keywords. It does not execute parsing logic itself; instead it supplies the symbolic text used by debuggers, dumpers, and disassemblers.

## Important APIs/Data Structures
There are no functions in this file. Its important exported data are global decode arrays such as `acpi_gbl_bm_decode[]`, `acpi_gbl_consume_decode[]`, `acpi_gbl_mem_decode[]`, `acpi_gbl_sbt_decode[]`, `acpi_gbl_fc_decode[]`, `acpi_gbl_ptyp_decode[]`, `acpi_gbl_clock_input_mode[]`, and many similar tables keyed by bitfield values in AML resource descriptors.

## Control Flow
Control flow is minimal because the file is declarative. Consumers index into the appropriate table based on a parsed descriptor field and emit the corresponding keyword; this file's only job is to keep those mappings centralized and compile-time constant.

## Dependencies
The tables are available only when ACPICA debug, debugger, or disassembler builds are enabled. The surrounding code depends on `acresrc.h` and ACPICA resource-parsing logic elsewhere to decide which index to use for each table.

## Integration Points
Resource dump and disassembly code rely on these arrays to turn raw encoded values into readable ASL-like text. Because the same decode tables are shared by multiple tools, this file keeps textual vocabulary consistent across ACPICA's resource-reporting surfaces.

## Risks
Since this file is pure metadata, the main risk is drift from the ACPI specification or from the parser's expected index ranges. A wrong or missing table entry would not corrupt parsing, but it would mislead diagnostics and disassembly output.

## Test/Build Signals
The compile-time guard around the whole file is the primary build signal. Runtime validation mostly means exercising resource dump/disassembler paths and checking that common descriptor attributes, serial-bus subtypes, UART options, pin-config modes, and clock-input units render with the expected strings.
