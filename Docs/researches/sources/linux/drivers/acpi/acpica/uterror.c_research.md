# Research: sources/linux/drivers/acpi/acpica/uterror.c

## Purpose
`uterror.c` centralizes formatted ACPICA error/warning output for predefined-name validation, namespace lookup failures, and method-execution failures. It is a presentation layer for higher-level diagnostics.

## Important APIs/data structures
- Predefined-name reporters: `acpi_ut_predefined_warning()`, `acpi_ut_predefined_info()`, `acpi_ut_predefined_bios_error()`.
- Namespace-lookup reporter: `acpi_ut_prefixed_namespace_error()`.
- Method-failure reporter: `acpi_ut_method_error()`.
- An obsolete helper `acpi_ut_namespace_error()` remains under `__OBSOLETE_FUNCTION`.
- Inputs often include namespace path strings, `node_flags`, and `acpi_status` codes.

## Control flow
The predefined-name helpers share the same gating rule: if the namespace node has `ANOBJ_EVALUATED` set, suppress repeat output. Otherwise they print a message prefix containing the pathname and then forward a varargs payload to `acpi_os_vprintf()`.

`acpi_ut_prefixed_namespace_error()` chooses between BIOS-error and generic-error severity based on the lookup status, constructs a full pathname with `acpi_ns_build_prefixed_pathname()`, prints the message plus `acpi_format_exception()`, then frees the pathname buffer. `acpi_ut_method_error()` optionally resolves a relative path to a node and prints the node pathname followed by the previously encountered exception.

## Dependencies
- Compiled only when `ACPI_NO_ERROR_MESSAGES` is not defined.
- Uses namespace helpers such as `acpi_ns_build_prefixed_pathname()`, `acpi_ns_get_node()`, and `acpi_ns_print_node_pathname()`.
- Uses `acpi_format_exception()` for consistent status text.
- Relies on message-prefix macros like `ACPI_MSG_WARNING` and `ACPI_MSG_BIOS_ERROR`.

## Integration points
This file is called by evaluation, namespace, and predefined-validation code to produce uniform diagnostic output. The `ANOBJ_EVALUATED` suppression rule is particularly important for frequently executed methods that would otherwise flood logs.

## Risks
- Diagnostics are intentionally throttled for predefined objects after first evaluation, which reduces log spam but can hide repeated runtime manifestations of the same problem.
- The obsolete namespace helper is still present behind a feature macro, so code readers need to distinguish active and inactive diagnostic paths.
- These functions only report; they do not alter control flow or status propagation, so callers must still return the correct errors.

## Test/build signals
The primary build signal is `#if !defined (ACPI_NO_ERROR_MESSAGES)`. Runtime confirmation comes from formatted messages containing full pathnames and translated exception names. There are no embedded tests.
