# Research: sources/linux/drivers/acpi/acpica/dbobject.c

## Purpose

`dbobject.c` implements debugger-side decoding and display of internal ACPICA objects and live control-method state. It is the formatting layer used when the debugger needs to show locals, arguments, references, namespace nodes, or failure context for a running method.

## Important APIs and Data Structures

- `acpi_db_dump_method_info`: prints method locals and arguments after non-control failures.
- `acpi_db_decode_internal_object`: compact decoder for operand objects such as integers, strings, buffers, and generic operands.
- `acpi_db_display_internal_object`: top-level formatter that branches on descriptor type (`parser`, `named`, `operand`) and decodes references.
- `acpi_db_decode_locals`, `acpi_db_decode_arguments`: enumerate initialized method-frame slots.
- `static acpi_db_decode_node`: formats `struct acpi_namespace_node`, including method-arg/local pseudo-node flags.
- `struct acpi_walk_state`, `struct acpi_thread_state`, `union acpi_operand_object`, and `struct acpi_namespace_node` are the primary live structures being inspected.

## Control Flow

- `acpi_db_dump_method_info` short-circuits for module-level code, control exceptions, deferred subtree execution, or absent thread context, then prints locals and arguments for the current method frame.
- `acpi_db_decode_internal_object` validates descriptor type and emits a short type-specific rendering: integers print as 64-bit hex, strings show length and truncated content, buffers show length and up to eight bytes.
- `acpi_db_display_internal_object` is the main recursive dispatcher. Named descriptors go through `acpi_db_decode_node`; operand descriptors branch again on ACPI type, with special handling for `ACPI_TYPE_LOCAL_REFERENCE`.
- Reference decoding covers locals, args, index references into buffers/packages, `RefOf`, named references, and debug/table references, often resolving the underlying object via the supplied `walk_state`.
- `acpi_db_decode_locals` and `acpi_db_decode_arguments` first decide whether any slots are initialized, then print only populated slots for the current method node.

## Dependencies

- Namespace attachment helpers: `acpi_ns_get_attached_object`.
- Descriptor/type metadata helpers: `ACPI_GET_DESCRIPTOR_TYPE`, `acpi_ut_get_descriptor_name`, `acpi_ut_get_object_type_name`, `acpi_ut_get_reference_name`, `acpi_ut_get_node_name`.
- Execution context from `struct acpi_walk_state` populated by dispatcher files such as `dsmethod.c` and `dsmthdat.c`.

## Integration Points

- Used by `dbmethod.c` when showing values after debugger-driven writes to args/locals.
- Called from `dsmethod.c` method-error handling when the debugger is compiled in, giving users a post-failure view of the current frame.
- Reference decoding depends on the pseudo-nodes and slot semantics initialized in `dsmthdat.c`.

## Risks

- Output is only as accurate as the current `walk_state`; passing `NULL` or a stale frame limits reference resolution.
- The formatter intentionally truncates long strings and buffers, so it is diagnostic rather than lossless.
- Some reference classes are only lightly decoded, and unsupported/unknown descriptor combinations degrade to raw pointer-oriented output.

## Test and Build Signals

- This file is debugger-only and emits textual inspection output rather than machine-checkable results.
- Good runtime signals are presence or absence of initialized locals/args, correctly decoded references, and method-failure dumps that line up with `dsmethod.c` stack traces.
- No dedicated compile-time feature gate appears inside the file beyond normal debugger inclusion.
