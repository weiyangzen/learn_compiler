# Research: sources/linux/drivers/acpi/acpica/dsmthdat.c

## Purpose

`dsmthdat.c` manages control-method arguments and local variables as pseudo-namespace nodes. It initializes frame slots, stores and retrieves values with correct reference semantics, supports indirect stores through argument references, and cleans up frame state when a method terminates.

## Important APIs and Data Structures

- `acpi_ds_method_data_init`, `acpi_ds_method_data_delete_all`: frame setup and teardown.
- `acpi_ds_method_data_init_args`: installs incoming parameters into a new frame.
- `acpi_ds_method_data_get_node`, `acpi_ds_method_data_get_value`: resolve arg/local slots and fetch their current object values.
- `acpi_ds_store_object_to_local`: core store path for AML `Store` into args/locals.
- Internal helpers: `acpi_ds_method_data_set_value`, `acpi_ds_method_data_delete_value`.
- `walk_state->arguments[]` and `walk_state->local_variables[]`: arrays of pseudo-`struct acpi_namespace_node` entries with `ANOBJ_METHOD_ARG` or `ANOBJ_METHOD_LOCAL` flags.

## Control Flow

- Frame initialization seeds each arg/local slot with a pseudo-node name (`ArgX` or `LocalX` encoding), descriptor type `NAMED`, type `ANY`, and the proper method-slot flag.
- Argument initialization walks the incoming operand array up to both `ACPI_METHOD_NUM_ARGS` and the declared parameter count, then stores each object by reference into the method frame.
- Slot lookup validates the requested arg/local index and returns the corresponding pseudo-node.
- Value retrieval checks for an installed object, optionally materializes a zero integer when interpreter slack mode is enabled, otherwise reports uninitialized-arg or uninitialized-local errors. Returned objects receive an added reference.
- Slot deletion clears the node's object pointer and removes a reference when the attached object is an operand object.
- `acpi_ds_store_object_to_local` handles normal overwrite, optional copy-on-store when the source object has multiple references, and the ACPI-specific indirect-store rule for args that currently hold `RefOf` references to other namespace nodes.

## Dependencies

- Namespace object attach/detach helpers: `acpi_ns_get_attached_object`, `acpi_ns_detach_object`.
- Reference management: `acpi_ut_add_reference`, `acpi_ut_remove_reference`.
- Copy/store helpers: `acpi_ut_copy_iobject_to_iobject`, `acpi_ex_store_object_to_node`.
- Execution tracing: `acpi_ex_trace_args`.
- Global interpreter slack option: `acpi_gbl_enable_interpreter_slack`.

## Integration Points

- `dsmethod.c` uses this file for method-frame initialization, parameter installation, and full cleanup at method exit.
- `dbobject.c` depends on the pseudo-node representation here to display locals and arguments.
- `dbmethod.c` debugger writes into args/locals flow through `acpi_ds_store_object_to_local`, so the debugger gets the same semantics as AML execution.
- Reference-resolution logic in `dsobject.c` and interpreter evaluation relies on these pseudo-nodes being addressable namespace-like objects.

## Risks

- Indirect-store behavior for args holding `RefOf` references is intentionally non-obvious but required by AML semantics; this is a maintenance hazard.
- Slack-mode auto-initialization changes failure behavior by materializing zero-valued integers, which can mask firmware mistakes.
- Copy-on-store rules depend on reference counts; mistakes here would cause either aliasing bugs or leaked object references.

## Test and Build Signals

- Runtime behavior is observable through correct arg/local resolution, absence of leaked references after method termination, and expected indirect-store semantics.
- Debug builds emit deletion and store traces for slots.
- An obsolete `acpi_ds_method_data_get_type` helper exists only when `ACPI_OBSOLETE_FUNCTIONS` is enabled.
