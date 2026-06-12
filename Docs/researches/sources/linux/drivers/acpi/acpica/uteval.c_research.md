# Research: sources/linux/drivers/acpi/acpica/uteval.c

## Purpose
`uteval.c` provides reusable object-evaluation helpers for common ACPICA internal queries, especially device status and power-related methods. It wraps namespace evaluation with expected-return-type checking and automatic object cleanup.

## Important APIs/data structures
- Generic helper: `acpi_ut_evaluate_object()`.
- Specializations: `acpi_ut_evaluate_numeric_object()`, `acpi_ut_execute_STA()`, and `acpi_ut_execute_power_methods()`.
- Main transient structure: `struct acpi_evaluate_info`.
- Return-value typing is expressed with bitmasks such as `ACPI_BTYPE_INTEGER`, `ACPI_BTYPE_BUFFER`, `ACPI_BTYPE_STRING`, and `ACPI_BTYPE_PACKAGE`.

## Control flow
`acpi_ut_evaluate_object()` allocates and fills `acpi_evaluate_info`, calls `acpi_ns_evaluate()`, checks whether a return object exists, maps the returned operand-object type to the bitmask form, and validates that it matches `expected_return_btypes`. On mismatch it logs through `ACPI_ERROR_METHOD`, drops the returned object's reference, and fails with `AE_TYPE`.

The helper also contains an interpreter-slack escape hatch: when `acpi_gbl_enable_interpreter_slack` is enabled and the caller expected no return value, an unexpected implicit return object is silently discarded.

The specialized wrappers then consume the validated object:
- `acpi_ut_evaluate_numeric_object()` extracts an integer value and drops the reference.
- `acpi_ut_execute_STA()` treats missing `_STA` as "present/enabled" by returning `ACPI_UINT32_MAX`.
- `acpi_ut_execute_power_methods()` loops across method names, recording per-method `u8` values, tolerating `AE_NOT_FOUND`, and returning success if at least one method executed.

## Dependencies
- Namespace evaluation via `acpi_ns_evaluate()`.
- Logging and type-name helpers from `accommon.h` and `utdecode.c`.
- Reference management from `utdelete.c`.
- Uses method-name macros such as `METHOD_NAME__STA`.

## Integration points
This file is a convenience layer for other ACPICA subsystems that need to query AML methods without open-coding evaluation boilerplate. Device enumeration, power management, and ID extraction code all benefit from its consistent type checking and cleanup.

## Risks
- `acpi_ut_execute_STA()` deliberately treats missing `_STA` as fully present/functional, which matches the spec but can hide firmware omissions from higher-level callers unless they explicitly care about method presence.
- The generic helper allocates an evaluation-info block per call, so very hot paths could pay noticeable allocation overhead.
- Interpreter-slack mode changes semantics by discarding unexpected returns, which can make debugging firmware behavior harder.

## Test/build signals
No direct tests are present. Runtime signals are the logged method errors and well-defined status returns such as `AE_NOT_FOUND`, `AE_NOT_EXIST`, and `AE_TYPE`. The source comments explicitly document the expected behavior for missing `_STA` and partially missing power methods.
