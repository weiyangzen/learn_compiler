# Research: sources/linux/tools/power/acpi/common/cmfsize.c

## Purpose

`cmfsize.c` provides the ACPICA tools helper `cm_get_file_size()` for determining the size of an already open file without changing its final file position.

## Important APIs and Data Structures

The sole API is `u32 cm_get_file_size(ACPI_FILE file)`. It uses `ftell()`, `fseek()`, `SEEK_END`, `SEEK_SET`, `acpi_status`, and the `ACPI_UINT32_MAX` error sentinel.

## Control Flow

The function records the current offset, seeks to EOF, reads the file size, seeks back to the original offset, and returns the size. Any offset or seek failure prints to `stderr` and returns `ACPI_UINT32_MAX`.

## Dependencies

It depends on ACPICA headers `acpi/acpi.h`, `accommon.h`, and `acapps.h`, plus the C stdio file model.

## Integration Points

The acpidump file reader and verbose output paths use this helper before allocating buffers or reporting output sizes.

## Risks

The return type is `u32`, so files larger than 4 GiB cannot be represented safely. Callers must explicitly check `ACPI_UINT32_MAX` to distinguish errors from a theoretical maximum-sized file.

## Test and Build Signals

Signals include ACPICA tool builds resolving `cm_get_file_size()`, correct size results for binary ACPI table files, restored file position after the call, and error paths for non-seekable or invalid streams.
