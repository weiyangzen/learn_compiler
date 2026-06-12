# Research: sources/linux/drivers/acpi/acpica/rsdumpinfo.c

## Purpose
`rsdumpinfo.c` is a declarative metadata file. It defines the `struct acpi_rsdump_info` tables that tell `rsdump.c` how to print every supported resource descriptor, shared flag block, serial-bus subtype, and PCI routing table entry.

## Important APIs/Data Structures
- Dozens of `struct acpi_rsdump_info` arrays such as `acpi_rs_dump_irq`, `acpi_rs_dump_dma`, `acpi_rs_dump_address16/32/64`, `acpi_rs_dump_gpio`, `acpi_rs_dump_uart_serial_bus`, and `acpi_rs_dump_prt`.
- Macros `ACPI_RSD_OFFSET`, `ACPI_PRT_OFFSET`, and `ACPI_RSD_TABLE_SIZE` encode field offsets and table sizes.
- `ACPI_RS_DUMP_COMMON_SERIAL_BUS` is a shared macro fragment reused by I2C/SPI/UART/common serial-bus dump tables.
- Decode-string tables such as `acpi_gbl_shr_decode`, `acpi_gbl_consume_decode`, and similar globals are referenced as lookup tables for flag pretty-printing.

## Control Flow
- There is no executable control flow in normal operation; the arrays are consumed by `acpi_rs_dump_descriptor` in `rsdump.c`.
- Each table’s first entry encodes the table length and often the title.
- Subsequent entries define output opcodes, field offsets, display labels, and optional decode arrays.
- Shared address, memory, and I/O flag tables are factored separately so address-family dumpers can compose them.

## Dependencies
- Enabled only when `ACPI_DEBUG_OUTPUT`, `ACPI_DISASSEMBLER`, or `ACPI_DEBUGGER` is set.
- Depends on resource layout definitions in `acresrc.h`.
- Consumed by global dump dispatch arrays assembled in `rsinfo.c`.

## Integration Points
- `rsdump.c` is the sole execution engine for this metadata.
- The contents must stay aligned with conversion tables in files like `rsaddr.c`, `rsserial.c`, `rsirq.c`, `rsio.c`, and `rsmemory.c`.
- The PCI routing table dump metadata complements `_PRT` creation logic in `rscreate.c`.

## Risks
- This file is schema-like: a wrong offset, opcode, or decode table silently produces misleading diagnostics.
- New resource types require both new arrays here and new dispatch wiring in `rsinfo.c`.
- Compile-time guards mean changes may not be exercised in minimal production builds.

## Test/Build Signals
- Entire file content is wrapped in debug/disassembler build guards.
- No functions exist here, so validation comes from successful compilation and correct runtime dumps.
- Reuse macros reduce duplication but make table mistakes mechanically easy to propagate.
