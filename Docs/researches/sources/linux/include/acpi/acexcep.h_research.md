# Research: sources/linux/include/acpi/acexcep.h

## Purpose
`acexcep.h` defines the `acpi_status` exception namespace for ACPICA. It classifies all public and internal status codes, provides success/failure predicates, and optionally defines string lookup tables used by `acpi_format_exception` and help/compiler builds.

## Important APIs/data structures
The key macros are `AE_OK`, `ACPI_SUCCESS()`, `ACPI_FAILURE()`, exception class masks such as `AE_CODE_ENVIRONMENTAL`, `AE_CODE_PROGRAMMER`, `AE_CODE_ACPI_TABLES`, `AE_CODE_AML`, and `AE_CODE_CONTROL`, and classifiers like `ACPI_AML_EXCEPTION()`. The status codes cover environmental failures, caller errors, table validation errors, AML execution failures, and internal control-flow statuses. `struct acpi_exception_info` backs string tables when `ACPI_DEFINE_EXCEPTION_TABLE` is set.

## Control flow
There is no executable flow in the normal header path. Control is encoded in status values: subsystem functions return `AE_*`, callers branch through `ACPI_SUCCESS()` or `ACPI_FAILURE()`, and internal interpreter paths can use `AE_CTRL_*` codes to signal return, break, continue, pending execution, or traversal termination.

## Dependencies
The header depends on `acpi_status` from ACPICA type definitions and on build flags such as `ACPI_HELP_APP`, `ACPI_ASL_COMPILER`, and `ACPI_DEFINE_EXCEPTION_TABLE`. It is included by `acpi.h` before public ACPICA prototypes so every interface can share the same status vocabulary.

## Integration points
Every ACPICA and Linux ACPI API returning `acpi_status` integrates with this file. Logging macros in `acoutput.h` and public functions in `acpixf.h` use these codes for diagnostics, error propagation, and conditional stub behavior.

## Risks
Numeric stability matters: external code may compare exact `AE_*` values or class masks. Adding a status requires updating the matching `AE_CODE_*_MAX` and, when string tables are enabled, the corresponding name array in positional order. Internal `AE_CTRL_*` codes are failures numerically, so exposing them outside interpreter control paths can confuse ordinary error handling.

## Test/build signals
Build signals include successful compilation with and without `ACPI_DEFINE_EXCEPTION_TABLE`, `ACPI_HELP_APP`, and `ACPI_ASL_COMPILER`. Runtime tests should verify `acpi_format_exception()` for representative codes and ensure callers correctly handle both normal failures and AML/control-specific statuses.
