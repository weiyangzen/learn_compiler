# Research: sources/linux/drivers/acpi/acpica/exresnte.c

## Purpose
Resolves namespace nodes into usable runtime values or operand objects. It is the node-centric half of ACPICA operand resolution and is used when the interpreter stack contains namespace nodes instead of already-instantiated operand objects.

## Important APIs/Data Structures
- `acpi_ex_resolve_node_to_value` is the only exported routine.
- `struct acpi_namespace_node` provides node type, flags, attached object, and alias indirection.
- Field reads are delegated to `acpi_ex_read_data_from_field`; deferred package/buffer materialization is delegated to `acpi_ds_get_package_arguments` and `acpi_ds_get_buffer_arguments`.
- Object lifetime is handled via `acpi_ut_add_reference` before returning resolved objects.

## Control Flow
The function starts from a namespace node, fetches the attached object and node type, then collapses one level of alias or method-alias indirection. Device, thermal, method, and pseudo-nodes representing method locals/args are considered already resolved and returned unchanged. For regular typed nodes, the routine requires an attached object and then branches on the namespace type: packages and buffers are forced through deferred argument evaluation; strings and integers are type-checked and simply refcounted; field-like nodes are read immediately into value objects; mutex/power/processor/event/region nodes return the attached object directly; and only a small subset of reference classes (`TABLE`, `REFOF`, `INDEX`) are allowed to survive as named values. The resolved object pointer replaces the node pointer on success.

## Dependencies
Includes `accommon.h`, `acdispat.h`, `acinterp.h`, and `acnamesp.h`. It depends on the dispatcher for deferred object construction and on field-read logic for field-valued nodes.

## Integration Points
Called by the generic resolver in `exresolv.c` whenever a stack slot still contains a namespace node. It is also part of string-based `DerefOf` and similar flows where namespace lookup resolves to a node first and a value second.

## Risks
The function must distinguish between node types that intentionally have no attached subobject and nodes that are merely uninitialized; getting that boundary wrong changes AML-visible errors. Field nodes are eagerly read here, so callers that wanted metadata instead of the current field value must avoid this path. Alias handling assumes exactly one level of indirection by construction.

## Test/Build Signals
The file has crisp diagnostics for uninitialized nodes, unexpected attached object types, unsupported references, and unknown node types. Coverage should include aliases, packages/buffers with deferred arguments, field nodes, method locals/args masquerading as nodes, and nodes with no attached object.
