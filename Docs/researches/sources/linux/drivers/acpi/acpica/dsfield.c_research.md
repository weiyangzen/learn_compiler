# Research: sources/linux/drivers/acpi/acpica/dsfield.c

## Purpose

`dsfield.c` creates and initializes ACPICA field-related namespace objects during table load and execution. It covers `CreateField`-style buffer fields, `Field`, `BankField`, and `IndexField` declarations, including late-evaluation metadata and field-list parsing.

## Important APIs and Data Structures

- `acpi_ds_create_buffer_field`: creates a `BufferField` namespace object and saves AML needed for late evaluation.
- `acpi_ds_init_field_objects`: pre-creates namespace nodes for named field units in a field list.
- `acpi_ds_create_field`, `acpi_ds_create_bank_field`, `acpi_ds_create_index_field`: create operation-region-backed field objects.
- `static acpi_ds_get_field_names`: core parser for field-list elements such as reserved fields, access overrides, connections, and named fields.
- `struct acpi_create_field_info`: accumulates field flags, bit position, region/register references, connection metadata, and current field node.
- `struct acpi_namespace_node`, `union acpi_parse_object`, `struct acpi_walk_state`, `union acpi_operand_object`.

## Control Flow

- Buffer-field creation identifies the destination name operand position based on opcode form, resolves or creates the namespace node, and avoids recreating the object if one is already attached.
- For newly created buffer fields, it allocates a `BufferField` operand object, stores AML start/length in the associated secondary object, points the object back at its namespace node, and attaches it to the node.
- `acpi_ds_init_field_objects` walks only named entries of a `Field`/`BankField`/`IndexField` list and inserts namespace nodes during execute parsing, marking them temporary for normal control methods.
- `acpi_ds_get_field_names` is the semantic pass over the field list. It advances bit positions for reserved fields, updates access flags and attributes, records `Connection()` resources or named templates, resolves each named field node, and calls `acpi_ex_prep_field_value` the first time a field object must actually be created.
- `acpi_ds_create_field` resolves the target operation region, initializes a fresh `acpi_create_field_info`, parses all named field entries, and allocates a PCC internal buffer for platform communication regions.
- `acpi_ds_create_bank_field` and `acpi_ds_create_index_field` resolve their supporting register nodes, populate `acpi_create_field_info`, and reuse the common field-name walker.

## Dependencies

- Namespace services: `acpi_ns_lookup`, `acpi_ns_attach_object`, `acpi_ns_get_attached_object`.
- Field-construction helpers: `acpi_ex_prep_field_value`.
- Parser helpers: `acpi_ps_get_arg`.
- Optional disassembler/compiler support: `acpi_ds_create_external_region`, `acpi_dm_add_op_to_external_list` under `ACPI_ASL_COMPILER`.
- Optional execution-app seeding: `ae_lookup_init_file_entry` under `ACPI_EXEC_APP`.

## Integration Points

- Produces field objects later consumed by `dsargs.c` for deferred argument execution and by `dsopcode.c` for operand evaluation.
- Inserts named field nodes into the namespace during method execution or table load, so it directly affects later lookup/evaluation behavior.
- The field-list parsing logic is central to region-backed hardware access across the interpreter.

## Risks

- Bit-position accounting must be exact; overflows beyond `u32` are checked and treated as errors because incorrect field offsets would misaddress hardware.
- Reusing `data_register_node` to stash the parent op for bank fields is a deliberate shortcut documented in comments and could confuse future maintenance.
- Temporary node rules differ between module-level code and normal methods, so lifetime bugs can appear if flags are misapplied.

## Test and Build Signals

- `ACPI_ASL_COMPILER` and `ACPI_EXEC_APP` add meaningful alternate paths for disassembly-time externals and initialization-file seeding.
- Runtime success shows up as resolvable field nodes with attached field objects and correct later field I/O.
- Failures are surfaced through namespace errors, overflow diagnostics, and bad-opcode checks during field-list parsing.
