# Research: sources/linux/include/acpi/platform/acgcc.h

## Purpose
Defines GCC-specific ACPICA compiler hooks, attributes, and portability macros used by ACPICA code across kernel and user-space builds.

## Important APIs/Data Structures
Important macros include `ACPI_INLINE`, `ACPI_GET_FUNCTION_NAME`, `ACPI_PRINTF_LIKE`, `ACPI_UNUSED_VAR`, `COMPILER_VA_MACRO`, `ACPI_USE_NATIVE_MATH64`, `ACPI_FALLTHROUGH`, `ACPI_FLEX_ARRAY`, and `ACPI_NONSTRING`.

## Control Flow
Preprocessor checks provide `<stdarg.h>` or `<linux/stdarg.h>`, define `__has_attribute` if missing, and enable fallthrough/nonstring attributes only when GCC reports support.

## Dependencies
Depends on GCC-compatible predefined behavior and optional `__KERNEL__` to select the stdarg header.

## Integration Points
Used by ACPICA code for inline functions, debug names, printf-format checking, flexible arrays inside unions, and warning suppression in Linux and ACPICA utility builds.

## Risks
Compiler attribute availability differs across GCC versions; fallback definitions must compile cleanly on older compilers. `ACPI_FLEX_ARRAY` affects structure layout patterns and must remain compatible with ACPICA usage.

## Test/Build Signals
Warnings-free GCC builds of ACPICA and Linux ACPI code are the signal, especially with format checking, fallthrough warnings, and unterminated-string diagnostics enabled.
