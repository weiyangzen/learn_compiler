# Research: sources/linux/drivers/acpi/acpica/dsobject.c

## Purpose

`dsobject.c` translates parse objects into compact ACPICA internal operand objects and attaches them to namespace nodes. It is the main bridge between AML parse trees and runtime object representations for constants, strings, buffers, packages, references, and named objects.

## Important APIs and Data Structures

- `acpi_ds_build_internal_object`: generic parse-op to operand-object translation.
- `acpi_ds_build_internal_buffer_obj`: materializes a `Buffer` object from declared length and byte-list initializer.
- `acpi_ds_create_node`: creates and attaches an object for a named namespace node.
- `acpi_ds_init_object_from_op`: per-type initialization of a newly created operand object.
- `union acpi_parse_object`, `union acpi_operand_object`, `struct acpi_namespace_node`, and `struct acpi_walk_state`.

## Control Flow

- `acpi_ds_build_internal_object` special-cases `AML_INT_NAMEPATH_OP`: it either resolves the namespace node immediately or defers resolution for package elements to preserve forward/external references. It then allocates an internal object matching the opcode's declared object type and delegates initialization to `acpi_ds_init_object_from_op`.
- For package-contained unresolved namepaths, it records the scope node and AML pointer on the reference object so deferred package resolution can happen later.
- `acpi_ds_build_internal_buffer_obj` either reuses an existing named buffer object or creates a new one, validates that the initializer is a bytelist, picks the larger of declared length and initializer length, allocates zeroed storage, copies initializer bytes, and marks the object data-valid.
- `acpi_ds_create_node` prevents double initialization, skips names without arguments, builds the internal object for the first child argument, retypes the namespace node to match the object, attaches it, and drops the local reference.
- `acpi_ds_init_object_from_op` performs type-specific filling:
  - Buffers and packages record AML start/length for deferred evaluation.
  - Integers resolve AML constants and literals, including 32-bit table truncation warnings.
  - Strings point directly into ACPI-table storage and mark the pointer static.
  - Local/arg references map AML opcodes to pseudo-nodes from `dsmthdat.c`.
  - Namepath/debug references become `ACPI_REFCLASS_NAME` or `ACPI_REFCLASS_DEBUG`.

## Dependencies

- Opcode metadata: `acpi_ps_get_opcode_info`.
- Namespace lookup and attach: `acpi_ns_lookup`, `acpi_ns_attach_object`, `acpi_ns_get_attached_object`.
- Deferred package handling: `acpi_ds_build_internal_package_obj` from elsewhere in the dispatcher.
- Reference and constant helpers: `acpi_ds_method_data_get_node`, `acpi_ex_truncate_for32bit_table`.
- Memory/object management: `acpi_ut_create_internal_object`, `acpi_ut_remove_reference`, `acpi_ut_delete_object_desc`.

## Integration Points

- Used during namespace loading and execute-time object creation across the dispatcher.
- Feeds deferred-evaluation paths in `dsargs.c` and `dsopcode.c` by storing AML ranges on buffer/package objects.
- Reference objects created here are later resolved or dereferenced by interpreter execution and debugger display logic.

## Risks

- Package-element namepath deferral is compatibility-driven and deliberately postpones resolution, which makes package semantics more complex than most other object types.
- Several cases share object fields in overloaded ways, so a wrong opcode/type pairing can quietly corrupt later interpretation.
- Buffer creation may re-use an existing named object, so callers must respect the ownership/lifetime model around named buffers.

## Test and Build Signals

- Runtime signals include successful namespace attachment, correctly sized buffer objects, and expected constant truncation warnings for 32-bit tables.
- The file reports type/initializer mismatches with explicit ACPICA errors and warnings.
- No direct build-time feature flags dominate this file, but its behavior depends heavily on broader parser and interpreter support being present.
