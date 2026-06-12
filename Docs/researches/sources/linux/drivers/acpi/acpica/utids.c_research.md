# Research: sources/linux/drivers/acpi/acpica/utids.c

## Purpose
Evaluates standard ACPI device-identification methods (`_HID`, `_UID`, `_CID`, `_CLS`) and converts their returned objects into normalized string-oriented PNP ID structures.

## Important APIs/data structures
- `acpi_ut_execute_HID()`, `acpi_ut_execute_UID()`, `acpi_ut_execute_CID()`, `acpi_ut_execute_CLS()`.
- Return types: `struct acpi_pnp_device_id` and `struct acpi_pnp_device_id_list`.
- Conversion helpers: `acpi_ex_eisa_id_to_string()`, `acpi_ex_integer_to_string()`, `acpi_ex_pci_cls_to_string()`.
- Generic evaluation dependency: `acpi_ut_evaluate_object()`.

## Control flow
Each helper evaluates one well-known method on a device node with a constrained bitmap of acceptable return types. `_HID` accepts integer EISAIDs or strings and always returns a single allocated string record. `_UID` accepts integer or string and normalizes integers to decimal strings. `_CID` is the most complex: it accepts integer/string/package, interprets a non-package result as a single-element list, validates every package element type, computes total string storage, allocates one contiguous list-plus-string buffer, and converts each entry in place. `_CLS` expects a package, extracts up to three integer bytes for PCI class/subclass/prog-if, and builds the final `BBSSPP` string.

## Dependencies
- Evaluation/lifetime: `acpi_ut_evaluate_object`, `acpi_ut_remove_reference`.
- Conversion helpers from interpreter-side code in `acinterp.h`.
- Allocation helpers: `ACPI_ALLOCATE_ZEROED`.

## Integration points
Supports higher-level enumeration and device-matching logic that needs firmware IDs in normalized string form rather than raw AML objects. It builds directly on the generic evaluation wrappers from `uteval.c`.

## Risks
- Return-buffer ownership is transferred to the caller; every success path allocates new heap memory.
- `_CID` package validation is partial by design: it validates element types and sizes the buffer but otherwise trusts firmware ordering/content.
- `_CLS` tolerates short packages by leaving missing class-code bytes as zero.

## Test/build signals
- Strong regression targets: integer-vs-string `_HID`/`_UID`, single-vs-package `_CID`, mixed/invalid `_CID` element types, and short `_CLS` packages.
- Runtime failures surface as `AE_TYPE`, `AE_NO_MEMORY`, or method-evaluation statuses from `uteval.c`.
