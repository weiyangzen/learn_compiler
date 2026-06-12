# Research: sources/linux/drivers/acpi/acpica/utnonansi.c

## Purpose
This file supplies ACPICA-local replacements or wrappers for non-ANSI and "safe" string helpers that are needed across interpreter, debugger, and tool builds. It standardizes case conversion and bounded string operations without requiring every host environment to provide the same libc surface.

## Important APIs/Data Structures
The public helpers are `acpi_ut_strlwr()`, `acpi_ut_strupr()`, `acpi_ut_stricmp()`, `acpi_ut_safe_strcpy()`, `acpi_ut_safe_strcat()`, `acpi_ut_safe_strncat()`, and `acpi_ut_safe_strncpy()`. There are no custom data structures; the file is purely functional.

## Control Flow
The case-conversion routines walk a caller-provided string in place and apply `tolower()` or `toupper()` character by character, with early return on null pointers. The safe string helpers compute source or destination lengths first, report overflow risk via a boolean-style return value, and only call the underlying copy/concat primitive when the operation fits; `acpi_ut_safe_strncpy()` delegates to `strscpy_pad()` to force termination.

## Dependencies
The file depends on standard character and string helpers plus ACPICA conditional-build macros. The bounded-copy helpers are compiled only for debugger, application, or debug-output builds.

## Integration Points
These routines are general-purpose support code for ACPICA utilities, debug reporting, and memory-tracking metadata copies. `acpi_ut_safe_strncpy()` is notably used by debug allocation tracking to copy module names into fixed-size headers without overrunning the field.

## Risks
The "safe" helpers return `TRUE` on overflow risk rather than an `acpi_status`, so callers must interpret that convention correctly. Since most routines mutate caller buffers directly, passing immutable storage or incorrect buffer sizes would fail in the caller, not in this file.

## Test/Build Signals
Conditional compilation is the main build signal for the safe-string subset. Runtime checks should cover null inputs for case conversion, exact-fit versus overflow cases for copy/concat helpers, and case-insensitive comparison behavior for mixed-case strings.
