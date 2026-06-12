# Research: sources/linux/drivers/acpi/acpica/exdump.c

## Purpose
`exdump.c` provides deep interpreter debug-dump facilities for ACPICA internal objects and namespace nodes. It is a structured introspection module used only in debug-oriented builds to print descriptor contents, attached objects, reference targets, and package trees.

## Important APIs and data structures
- Public dump entry points: `acpi_ex_dump_operand()`, `acpi_ex_dump_namespace_node()`, `acpi_ex_dump_object_descriptor()`.
- Internal format/render helpers: `acpi_ex_out_string()`, `acpi_ex_out_pointer()`, `acpi_ex_dump_reference_obj()`, `acpi_ex_dump_package_obj()`, and the generic table-driven `acpi_ex_dump_object()`.
- Key data structure: `struct acpi_exdump_info`, used to describe what fields to print for each object type.
- Static descriptor tables exist for many operand classes, such as integer, string, buffer, package, device, event, method, field variants, region, mutex, and others.

## Control flow
The file is compiled only when `ACPI_DEBUG_OUTPUT` or `ACPI_DEBUGGER` is enabled. Its central design is table-driven: each object type maps to a `struct acpi_exdump_info` array whose first record is an init opcode naming table size, followed by typed field descriptors (pointer, integer width, node pointer, package dump, handler list, etc.).

`acpi_ex_dump_object_descriptor()` is the broadest entry point. It first distinguishes namespace nodes from operand objects, optionally prints the namespace node header, resolves the attached object when necessary, validates descriptor type and object type, dumps common fields, then dispatches to the object-type-specific info table. If an extra attached object exists, it dumps that as a second descriptor block.

`acpi_ex_dump_operand()` is a more direct rendering path for a single operand object. It contains specialized logic for references, buffers, integers, packages, regions, methods, fields, and synchronization objects, including recursive dumps of nested package elements or referenced field backing objects.

`acpi_ex_dump_reference_obj()` formats namespace-backed references through `acpi_ns_handle_to_pathname()` when possible, otherwise falls back to pointer/type output. `acpi_ex_dump_package_obj()` recursively walks packages with indentation and typed per-element rendering.

## Dependencies
- ACPICA namespace helpers from `acnamesp.h`.
- Utility helpers for descriptor names, type names, string printing, path conversion, and buffer dumps.
- Debug-only macros and printing infrastructure from `accommon.h`.

## Integration points
- Used by the interpreter, debugger, and other debug code when deep inspection of internal objects is needed.
- Complements `exdebug.c`, which is optimized for AML `Debug` object output rather than raw descriptor inspection.
- Understands field, region, method, notify, and reference objects created or manipulated by other executor/event files in this work item.

## Risks
- Debug-only code is broad and tightly coupled to internal layout; stale tables would misreport fields if object layouts changed.
- Recursive dumping of packages and attached objects can become noisy or expensive in heavily nested namespaces.
- Because it inspects raw internal structures, callers should not use it as a stable external ABI.

## Test/build signals
- Entire file is gated by `ACPI_DEBUG_OUTPUT || ACPI_DEBUGGER`.
- Useful signals include correct typed output for namespace nodes, reference objects, packages, regions, and extra attached objects, plus successful path rendering via `acpi_ns_handle_to_pathname()` when a reference has a valid node target.
