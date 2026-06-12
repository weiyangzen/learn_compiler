# Research: sources/linux/tools/power/acpi/tools/acpidump/apfiles.c

## Purpose

`apfiles.c` implements acpidump file I/O: opening redirected text output, writing individual binary ACPI table files, and loading binary table files into memory.

## Important APIs and Data Structures

The public APIs are `ap_open_output_file()`, `ap_write_to_binary_file()`, and `ap_get_table_from_file()`. The private `ap_is_existing_file()` prompts before overwriting output files on non-EFI builds.

## Control Flow

Output opening checks for overwrite, opens a text file, and updates global output state. Binary writes derive a lowercase signature-based filename, append an instance number for duplicate tables, and write the exact table length. File loading opens in binary mode, uses `cm_get_file_size()`, allocates a zeroed ACPICA buffer, and reads the whole file.

## Dependencies

It depends on ACPICA allocation/free macros, `cm_get_file_size()`, table length helpers from `apdump.c`, stdio, stat, and filename suffix conventions.

## Integration Points

It backs `acpidump -o`, binary dump mode `-b`, and file input mode `-f`.

## Risks

Overwrite prompting blocks interactive runs unless input is available. Binary filenames are derived only from table signatures plus instance, so working-directory collisions are possible.

## Test and Build Signals

Signals include output redirection, binary files named like `dsdt.dat` or numbered SSDTs, correct full-file reads, and failure handling for short writes, allocation failures, or missing input files.
