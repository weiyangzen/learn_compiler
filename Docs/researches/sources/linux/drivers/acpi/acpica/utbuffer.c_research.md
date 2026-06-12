# Research: sources/linux/drivers/acpi/acpica/utbuffer.c

## Purpose
`utbuffer.c` implements human-readable hex/ASCII dumps for arbitrary byte buffers. It is primarily a diagnostics and tooling utility.

## Important APIs/data structures
- `acpi_ut_dump_buffer()` prints a buffer with offset, data columns, and ASCII rendering.
- `acpi_ut_debug_dump_buffer()` gates dumping on ACPICA debug level/layer settings.
- Under `ACPI_APPLICATION`, `acpi_ut_dump_buffer_to_file()` performs the same dump formatting to a file handle.
- The display mode accepts byte/word/dword/qword formats plus the `DB_DISPLAY_DATA_ONLY` modifier.

## Control flow
The main dumper checks for a NULL buffer, coerces to byte display for short or odd-length inputs, and then emits 16-byte rows. Each row prints the base offset unless data-only mode is requested, formats each element in the selected width, pads past the end with spaces, and finally emits an ASCII/comment trailer where non-printable bytes become `.`.

`acpi_ut_debug_dump_buffer()` is a thin guard that checks `acpi_dbg_level` and `acpi_dbg_layer` before calling the core dumper.

## Dependencies
- Uses `accommon.h`, OSL printing via `acpi_os_printf()`, and ACPICA byte-move macros such as `ACPI_MOVE_16_TO_32`.
- Debug gating depends on global debug state.
- The application-only file-output path depends on `ACPI_FILE` and `fprintf`.

## Integration points
This file is pure support code. It is used when ACPICA needs to expose raw table, AML, or buffer contents to developers. The shared formatting between console and file output helps keep ACPICA tool output consistent.

## Risks
- The dump format assumes callers choose an appropriate display width; otherwise values may be visually misleading.
- The qword display path reads two adjacent dwords, so callers must still ensure the requested `count` and pointer are valid.
- Because `acpi_ut_debug_dump_buffer()` depends on debug masks, missing output can reflect configuration rather than absence of a call site.

## Test/build signals
The file itself contains no tests. Build behavior changes under `ACPI_APPLICATION`. Runtime signals are the emitted formatted dumps and the explicit `"Null Buffer Pointer in DumpBuffer!"` diagnostic for bad input.
