# Research: sources/linux/drivers/acpi/acpica/nsutils.c

## Purpose
`nsutils.c` collects namespace utility routines that do not belong to a specific load or walk phase. Its main responsibilities are pathname conversion between external ASL syntax and internal AML namestrings, lightweight namespace-handle validation, scope-property queries, and locked/unlocked namespace node lookup helpers.

## Important APIs/Data Structures
- `acpi_ns_internalize_name()` and `acpi_ns_externalize_name()` convert between printable pathnames such as `\\_SB.PCI0` and ACPICA’s internal segmented format.
- `struct acpi_namestring_info` is the working structure used by `acpi_ns_get_internal_name_length()` and `acpi_ns_build_internal_name()`.
- `acpi_ns_validate_handle()` converts `acpi_handle` values back to `struct acpi_namespace_node *`, with special handling for the root object.
- `acpi_ns_get_node_unlocked()` and `acpi_ns_get_node()` are the common pathname-to-node lookup entry points.
- `acpi_ns_local()`, `acpi_ns_opens_scope()`, and `acpi_ns_get_type()` expose namespace type metadata that other modules use to enforce scoping rules.

## Control Flow
- External-to-internal conversion first classifies prefix characters (`\\` and `^`), counts path segments, allocates a namestring buffer, and then packs each segment into 4-byte uppercase name segments with underscore padding.
- Internal-to-external conversion decodes root/parent prefixes plus dual-name or multi-name prefixes, validates that the supplied internal length is consistent, and reconstructs dotted path syntax.
- `acpi_ns_get_node_unlocked()` handles trivial root/null lookups, converts the pathname, seeds a `scope_info` state object, and delegates the real lookup to `acpi_ns_lookup()` in execute mode with `ACPI_NS_DONT_OPEN_SCOPE`.
- `acpi_ns_get_node()` is the locked wrapper around the unlocked helper, while `acpi_ns_terminate()` tears down the namespace subtree and root node.

## Dependencies
- Includes `amlcode.h` for namestring prefix constants and path macros.
- Depends on namespace internals such as `acpi_ns_lookup()`, `acpi_ns_delete_namespace_subtree()`, and `acpi_ns_delete_node()`.
- Uses mutex helpers from `accommon.h` and raw allocation helpers like `ACPI_ALLOCATE_ZEROED`/`ACPI_FREE`.

## Integration Points
- Path conversion is consumed widely by public namespace APIs, AML parser namepath handling, debugger output, and logging.
- `acpi_ns_validate_handle()` underpins nearly every public `acpi_handle`-based API in the namespace subsystem.
- The locked/unlocked node-lookup split is part of ACPICA’s general mutex discipline: internal callers can avoid nested locking when they already hold the namespace mutex.

## Risks
- Handle validation is intentionally shallow because ACPICA uses raw pointers as handles. That keeps overhead low but relies on unload/lifetime discipline elsewhere.
- Path conversion normalizes names to uppercase and underscore-padded segments; malformed inputs can be accepted, normalized, or rejected depending on where they fail.
- The unlocked lookup helper is safe only when callers already enforce namespace serialization.
- `acpi_ns_terminate()` assumes orderly teardown ordering between namespace nodes and attached objects.

## Test/Build Signals
- `ACPI_FUNCTION_TRACE`, `ACPI_DEBUG_PRINT`, and `ACPI_WARNING` hooks provide strong visibility into pathname conversion and invalid-type cases.
- The presence of both locked and unlocked entry points is a build-time design signal that callers are expected to be explicit about mutex ownership.
- This file does not embed test scaffolding; validation normally comes from handle-based public APIs, pathname round-trips, and namespace teardown paths.
