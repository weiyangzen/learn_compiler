# Research: sources/linux/tools/power/acpi/os_specific/service_layers/osunixdir.c

## Purpose

`osunixdir.c` provides ACPICA directory enumeration helpers backed by POSIX directory APIs.

## Important APIs and Data Structures

The public functions are `acpi_os_open_directory()`, `acpi_os_get_next_filename()`, and `acpi_os_close_directory()`. `struct external_find_info` stores the `DIR *`, requested file type, returned pathname buffer, and wildcard flag.

## Control Flow

Opening validates directory access, allocates an enumeration handle, and records whether files, directories, or both are requested. Iteration loops over `readdir()`, skips `.` and `..`, builds candidate paths, stats them, filters by requested type, and returns the next name. Close releases the directory and allocated buffers.

## Dependencies

It depends on POSIX `opendir()`, `readdir()`, `closedir()`, `stat()`, and ACPICA memory/status conventions.

## Integration Points

Linux ACPI table enumeration uses this abstraction to scan static, dynamic, and customized ACPI table directories without embedding POSIX details in table logic.

## Risks

Returned names are stored in an internal reusable buffer, so callers must copy them if needed after the next iteration or close. Filesystem changes during iteration may produce missing stat results or skipped entries.

## Test and Build Signals

Signals include correct enumeration of files and directories, clean close behavior, skipped dot entries, and successful acpidump customized table scanning.
