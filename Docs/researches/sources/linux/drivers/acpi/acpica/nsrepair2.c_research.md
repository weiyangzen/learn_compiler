# Research: sources/linux/drivers/acpi/acpica/nsrepair2.c

## Purpose
`nsrepair2.c` is the ACPICA post-validation repair layer for a small set of predefined control methods whose firmware return values are commonly malformed in the field. Instead of rejecting these results outright, it normalizes known BIOS mistakes so higher layers can still consume `_ALR`, `_CID`, `_CST`, `_FDE`/`_GTM`, `_HID`, `_PRT`, `_PSS`, and `_TSS`.

## Important APIs/Data Structures
- `acpi_ns_complex_repairs()` is the only externally visible entry point in this file. It receives an `acpi_evaluate_info`, the namespace node for the evaluated object, the prior validation status, and a mutable return-object pointer.
- `struct acpi_repair_info` and the static `acpi_ns_repairable_names[]` table map predefined names to specialized repair handlers.
- Per-name helpers such as `acpi_ns_repair_FDE()`, `acpi_ns_repair_CID()`, `acpi_ns_repair_CST()`, `acpi_ns_repair_PRT()`, `acpi_ns_repair_PSS()`, and `acpi_ns_repair_TSS()` encode method-specific heuristics.
- `acpi_ns_check_sorted_list()`, `acpi_ns_sort_list()`, and `acpi_ns_remove_element()` are the generic package-shape helpers used by multiple repair handlers.

## Control Flow
- `acpi_ns_complex_repairs()` first matches the namespace node name against `acpi_ns_repairable_names[]`. If no entry matches, it returns the original validation status unchanged.
- Name-specific repair functions inspect the returned operand object, sometimes replace it with a newly allocated object, and set `info->return_flags |= ACPI_OBJECT_REPAIRED` when they mutate the result.
- Package-oriented repairs validate expected subpackage counts and integer sort keys before sorting or pruning entries. `_CST` also rewrites the package count element after removals.
- String-oriented repairs create replacement string objects, strip leading `*`, and uppercase IDs for `_HID` and `_CID`.
- `_TSS` conditionally declines to sort when sibling `_PSS` exists, because the ACPI specification says `_TSS` power fields can be ignored in that configuration.

## Dependencies
- Includes `accommon.h` and `acnamesp.h`, and depends on ACPICA operand-object internals, namespace node naming, predefined warning macros, and reference counting helpers.
- Uses namespace lookup via `acpi_ns_get_node()` for the `_TSS` versus `_PSS` rule.
- Uses allocator/reference helpers such as `acpi_ut_create_buffer_object()`, `acpi_ut_create_string_object()`, and `acpi_ut_remove_reference()`.

## Integration Points
- Runs after predefined-name validation has already identified a type/package mismatch but before the result is handed back to callers.
- Feeds into the broader namespace evaluation path through `struct acpi_evaluate_info`, including its `full_pathname`, `node_flags`, and `return_flags`.
- Encodes ACPICA’s firmware-compatibility policy: tolerate certain broken BIOS outputs while still logging warnings or repair debug traces.

## Risks
- The repair logic assumes exact package layouts for each predefined method; partially corrupted packages can still trigger type/limit errors or be misinterpreted.
- Object replacement and element removal depend on correct reference-count handling. A mismatch here would leak or prematurely free returned objects.
- `_PRT` uses a heuristic that swaps fields when element 3 is not an integer. That is intentionally compatibility-focused, but it could hide nonstandard firmware encodings.
- Sorting uses a simple bubble sort and trusts earlier package cleanup; performance is acceptable for small firmware packages but not designed for general-purpose data structures.

## Test/Build Signals
- The file is instrumented with `ACPI_FUNCTION_TRACE`, `ACPI_DEBUG_PRINT`, and `ACPI_WARN_PREDEFINED`, which are the main observability hooks for repair behavior.
- There are no direct self-tests here; regression coverage comes indirectly from ACPICA predefined-method validation paths and firmware compatibility testing.
- Its comments explicitly document the field BIOS bugs each handler targets, which is a strong maintenance signal for compatibility-sensitive behavior.
