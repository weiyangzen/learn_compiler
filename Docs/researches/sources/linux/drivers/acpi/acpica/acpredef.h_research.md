# Research: sources/linux/drivers/acpi/acpica/acpredef.h

## Purpose
`acpredef.h` is the ACPICA contract table for predefined ACPI names. It encodes method argument expectations, legal return types, and package-shape metadata for reserved methods and resource-field names so ACPICA, the iASL compiler, and helper tools can validate firmware objects consistently.

## Important APIs/Data Structures
- `enum acpi_return_package_types` classifies supported package schemas such as fixed element lists, variable element lists, counted subpackages, UUID-paired subpackages, and custom validators.
- Argument packing macros such as `METHOD_0ARGS` through `METHOD_5ARGS`, `METHOD_GET_ARG_COUNT`, and `METHOD_GET_NEXT_TYPE` compress method signatures into a 16-bit argument descriptor.
- Return/package metadata macros `METHOD_RETURNS`, `METHOD_NO_RETURN_VALUE`, and `PACKAGE_INFO(...)` build compact table entries that pair predefined names with return constraints.
- Resource-width constants like `WIDTH_8`, `WIDTH_16`, `WIDTH_32`, `WIDTH_64`, `VARIABLE_DATA`, and `WIDTH_ADDRESS` describe legal bit widths for predefined resource tags.
- `acpi_gbl_predefined_methods[]` is the main table of reserved names and optional follow-on package descriptors.
- Under `ACPI_CREATE_RESOURCE_TABLE && ACPI_APPLICATION`, `acpi_gbl_resource_names[]` and `acpi_gbl_scope_names[]` provide similar metadata for ASL resource descriptor tags and reserved scopes.

## Control Flow
- There is no runtime control flow in the usual procedural sense; the file drives behavior through static tables.
- Consumers walk `acpi_gbl_predefined_methods[]` entry by entry. For simple return types, the method entry is sufficient; for package returns, the immediately following `PACKAGE_INFO` entry refines the expected internal shape.
- Argument decoding is symmetric: producers use the `METHOD_nARGS` macros to build descriptors, and validators use `METHOD_GET_ARG_COUNT` and `METHOD_GET_NEXT_TYPE` to unpack them.
- Conditional compilation selects whether this header emits real table definitions or just `extern` declarations.

## Dependencies
- Depends on ACPICA core type definitions such as `ACPI_TYPE_*`, `ACPI_RTYPE_*`, `u16`, and `u8`, which are referenced but not defined here.
- Resource-name sections depend on the width constants also used by resource parsing and ASL tooling.
- The table payload type `union acpi_predefined_info` is external to this file.

## Integration Points
- Namespace evaluation and predefined-name validation use this table to verify argument count, argument types, return types, and package layout.
- Resource-tag lookup in compiler/help-tool paths uses `acpi_gbl_resource_names[]` to validate fields like `_LEN`, `_MIN`, `_MAX`, and `_VEN`.
- ACPICA debugger and diagnostic utilities indirectly depend on this metadata when they report predefined-name mismatches.

## Risks
- The table is manually curated and very dense; a misplaced `PACKAGE_INFO` entry would silently misalign every following predefined-name record.
- The argument bit-packing scheme is compact but brittle. Changes to maximum argument count or object type encoding require coordinated consumer updates.
- Conditional compilation means some build targets see definitions while others only see declarations; mismatched configuration can produce duplicate-definition or missing-symbol issues.
- This file tracks ACPI-spec evolution closely, so spec drift is a recurring maintenance risk.

## Test/Build Signals
- Compile-time gates are the main build signal: `ACPI_CREATE_PREDEFINED_TABLE` controls method table definition, and `ACPI_CREATE_RESOURCE_TABLE && ACPI_APPLICATION` controls resource/scope tables.
- Comments explicitly state the table is shared by the kernel-resident subsystem, iASL, and `acpi_help`, which is a strong signal that regressions surface across multiple build products.
- The file has no executable self-test logic; validation quality depends on downstream consumers exercising predefined-name checks and resource-name lookups.
