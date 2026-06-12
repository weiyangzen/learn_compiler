# Research: sources/linux/drivers/acpi/acpica/dsopcode.c

## Purpose

`dsopcode.c` implements dispatcher support for AML opcodes that create or finalize regions, buffer fields, table regions, data objects, and bank fields. It is the point where partially described namespace objects receive evaluated operands and become fully usable runtime objects.

## Important APIs and Data Structures

- `acpi_ds_initialize_region`: thin wrapper over event-layer region initialization.
- `static acpi_ds_init_buffer_field`: final initializer for `CreateField`-family buffer fields.
- `acpi_ds_eval_buffer_field_operands`, `acpi_ds_eval_region_operands`, `acpi_ds_eval_table_region_operands`, `acpi_ds_eval_data_object_operands`, `acpi_ds_eval_bank_field_operands`: execute-time operand evaluators.
- `union acpi_operand_object` for buffers, regions, fields, and temporary operands.
- `struct acpi_walk_state`, `union acpi_parse_object`, `struct acpi_namespace_node`.

## Control Flow

- Region initialization simply fetches the attached region object and delegates to `acpi_ev_initialize_region`.
- Buffer-field initialization validates that the host is a buffer and the result target is a namespace node, computes bit offset/count based on the specific `CreateField` opcode, checks bounds against the host buffer length, initializes common field metadata, binds the host buffer object, updates reference counts, and marks the field data-valid.
- `acpi_ds_eval_buffer_field_operands` evaluates the host buffer and offset/length operands from the parse tree, resolves them, fetches the already attached field object, and passes the right operand tuple into `acpi_ds_init_buffer_field`.
- `acpi_ds_eval_region_operands` evaluates region address and length terms, resolves them to integers, stores them into the attached region object, warns on zero-length predefined regions, registers the address range, and marks the region data-valid.
- `acpi_ds_eval_table_region_operands` evaluates three identifying strings, looks up the matching ACPI table in the RSDT/XSDT, stores the table address, length, and pointer into the region object, and marks it data-valid.
- `acpi_ds_eval_data_object_operands` evaluates the first operand of `Buffer` or `Package` opcodes as a length/count, removes that temporary operand, builds the concrete buffer/package object, and publishes it in `walk_state->result_obj` when the parent context expects a result.
- `acpi_ds_eval_bank_field_operands` evaluates the bank-value term once, then walks each named field in the bank-field list and copies that resolved bank value into every attached bank-field object.

## Dependencies

- Event/table services: `acpi_ev_initialize_region`, `acpi_tb_find_table`, `acpi_get_table_by_index`.
- Operand creation and resolution: `acpi_ds_create_operands`, `acpi_ds_create_operand`, `acpi_ex_resolve_operands`, `acpi_ex_resolve_to_value`.
- Field/object constructors: `acpi_ex_prep_common_field_object`, `acpi_ds_build_internal_buffer_obj`, `acpi_ds_build_internal_package_obj`.
- Namespace/object lookup: `acpi_ns_get_attached_object`.
- Address-range tracking: `acpi_ut_add_address_range`.

## Integration Points

- Consumes field and region objects created earlier by `dsfield.c` and `dsobject.c`.
- Supplies fully initialized region and field metadata to later interpreter read/write paths and to deferred argument logic in `dsargs.c`.
- Table-region support connects AML declarations to ACPICA's table manager.

## Risks

- Buffer-field and region evaluation depend on correct operand ordering on the walk-state stack; mistakes here would silently target the wrong values.
- The file manages reference removal manually after operand resolution, so lifetime errors would show up as leaks or use-after-free issues.
- Zero-length regions only warn, preserving firmware compatibility but leaving unusable objects in the namespace.

## Test and Build Signals

- Runtime success is observable through valid data-ready flags on region/field/data objects and correct downstream accesses.
- Failure signals include explicit operand-type errors, buffer-limit violations, table-not-found messages, and bad-opcode returns.
- Debug builds emit region address/length traces and operand dumps that help verify correct evaluation.
