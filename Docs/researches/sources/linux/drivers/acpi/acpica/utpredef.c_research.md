# Research: sources/linux/drivers/acpi/acpica/utpredef.c

## Purpose
This file provides lookup and formatting helpers for ACPI predefined names, expected return types, predefined resource names, and method argument descriptions. It supports both runtime validation logic and tool-oriented reporting code built from the same ACPICA tables.

## Important APIs/Data Structures
Important routines are `acpi_ut_get_next_predefined_method()`, `acpi_ut_match_predefined_method()`, `acpi_ut_get_expected_return_types()`, and, in tool builds, `acpi_ut_match_resource_name()`, `acpi_ut_display_predefined_method()`, and `acpi_ut_get_resource_bit_width()`. The file relies on global predefined-name tables such as `acpi_gbl_predefined_methods` and `acpi_gbl_resource_names`, plus static name tables like `ut_rtype_names[]`.

## Control Flow
Lookup paths first apply cheap filters such as requiring a leading underscore, then linearly walk the relevant predefined table until a matching name segment is found. Formatting helpers turn bitfields or packed argument metadata into printable strings by iterating over bit positions or argument slots and concatenating the matching type names.

## Dependencies
The file depends on ACPICA predefined metadata definitions from `acpredef.h`, name-segment comparison helpers, and packed argument/return-type macros such as `METHOD_GET_ARG_COUNT()` and `METHOD_GET_NEXT_TYPE()`. The display-oriented functions additionally depend on libc-style `printf()` output for tool builds.

## Integration Points
Runtime predefined-name validation can use these helpers to recognize `_xxx` objects and describe expected return types in diagnostics. iASL and related utilities use the same code to print human-readable predefined method signatures and resource-width information.

## Risks
The table-walking logic must stay synchronized with the structure of the predefined metadata arrays, especially the rule that package-returning entries may have a following package-info record that must be skipped. Incorrect string formatting here would mostly damage diagnostics, but incorrect lookup/skip logic would misclassify predefined names.

## Test/Build Signals
Tool-only sections are gated by `ACPI_ASL_COMPILER` or `ACPI_HELP_APP`. Useful checks include correct matching of predefined `_` names, correct skipping of package-info companion entries, and stable string formatting for mixed return-type bitmasks and multi-argument method signatures.
