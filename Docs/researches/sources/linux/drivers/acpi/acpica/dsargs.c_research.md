# Research: sources/linux/drivers/acpi/acpica/dsargs.c

## Purpose

`dsargs.c` handles deferred execution of AML arguments for static objects whose final attributes are not immediately known at namespace-load time. It covers buffer fields, bank fields, buffers, packages, and operation regions.

## Important APIs and Data Structures

- `acpi_ds_get_buffer_field_arguments`, `acpi_ds_get_bank_field_arguments`, `acpi_ds_get_buffer_arguments`, `acpi_ds_get_package_arguments`, `acpi_ds_get_region_arguments`: public entry points for late argument evaluation.
- `static acpi_ds_execute_arguments`: shared helper that performs a two-phase parse/execute cycle over a deferred AML subtree.
- `struct acpi_walk_state`: temporary load-pass and execute-pass state holder.
- `struct acpi_namespace_node`: node context for the deferred object and its scope.
- `union acpi_operand_object`: source object whose `extra`, `buffer`, `package`, `region`, or field metadata contains deferred AML pointers and flags.

## Control Flow

- Each public entry point first checks `AOPOBJ_DATA_VALID`; if data is already materialized, it returns immediately.
- `acpi_ds_execute_arguments` allocates a temporary root parse op, creates a walk state, runs a load-pass parse flagged as `ACPI_PARSE_DEFERRED_OP`, deletes that parse tree, recreates the root op, then executes the same AML range in `ACPI_IMODE_EXECUTE`.
- Buffer-field and bank-field helpers obtain a secondary object with saved AML start/length, use the owning node or parent as scope, and execute the saved AML fragment.
- Buffer and package helpers use AML start/length stored directly on the object and execute relative to the object's namespace node.
- Region argument evaluation uses the region's secondary object to recover AML and scope, executes the argument AML, then registers the resolved address range with `acpi_ut_add_address_range`.
- Bank-field evaluation similarly adds the resolved region address range after the deferred bank value has been executed.

## Dependencies

- Parser services: `acpi_ps_alloc_op`, `acpi_ps_parse_aml`, `acpi_ps_delete_parse_tree`.
- Dispatcher setup: `acpi_ds_create_walk_state`, `acpi_ds_init_aml_walk`, `acpi_ds_delete_walk_state`.
- Namespace/object helpers: `acpi_ns_get_secondary_object`, node back-pointers stored on operand objects.
- Address-range tracking: `acpi_ut_add_address_range`.

## Integration Points

- `dsfield.c` and `dsopcode.c` create objects with deferred AML pointers that are later realized by these entry points.
- The interpreter and field-access code call these helpers on demand before touching data that may not yet be initialized.
- Debug output hooks (`acpi_ut_display_init_pathname`, `ACPI_DEBUG_PRINT`) tie into ACPICA tracing when execution tracing is enabled.

## Risks

- Deferred AML execution reparses and executes subtrees in isolation, so incorrect scope-node capture would produce late failures that can be hard to trace back to original namespace load.
- The two-pass temporary parse strategy is subtle and allocation-heavy compared with eager initialization.
- Region and bank-field address-range registration happens only after successful late execution; failures can leave partially initialized objects without tracked ranges.

## Test and Build Signals

- Success is mostly signaled by `AOPOBJ_DATA_VALID` becoming meaningful and by later consumers being able to access buffer/package/region metadata.
- Debug tracing can print initialization pathnames and AML pointers for deferred objects.
- There are no explicit tests in the file; correctness is generally observed indirectly through successful field and region access.
