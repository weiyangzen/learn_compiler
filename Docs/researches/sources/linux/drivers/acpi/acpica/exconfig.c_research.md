# Research: sources/linux/drivers/acpi/acpica/exconfig.c

## Purpose
`exconfig.c` implements namespace reconfiguration for AML `Load`, `LoadTable`, and `Unload`-related execution paths. It finds or materializes ACPI tables, installs them into the namespace, optionally binds parameter data, and exposes the table-handle representation used by AML.

## Important APIs and data structures
- `acpi_ex_load_table_op()`: resolves an ACPI table from signature/OEM IDs and loads it.
- `acpi_ex_load_op()`: loads a table from an operation region or buffer/field.
- `acpi_ex_unload_table()`: validates and forwards an unload request, but the source explicitly marks unload unsupported.
- Internal helpers: `acpi_ex_add_table()`, `acpi_ex_region_read()`.
- Data structures: `union acpi_operand_object` table handle with `reference.class = ACPI_REFCLASS_TABLE`, `struct acpi_table_header`, namespace nodes for root/parameter placement.

## Control flow
`acpi_ex_add_table()` creates the AML-visible DDB handle as an internal reference object with `AOPOBJ_DATA_VALID`, table class, and the resolved table index.

`acpi_ex_load_table_op()` creates an integer return object initialized to zero, exits the interpreter to call `acpi_tb_find_table()`, resolves optional `root_path` and `parameter_path` namespace nodes, then exits the interpreter again to `acpi_tb_load_table()`. After a successful load it creates a DDB handle, re-enters object initialization via `acpi_ns_initialize_objects()`, optionally stores the caller’s parameter object into `parameter_node`, dereferences the transient DDB handle, and returns all-ones in the integer result to indicate success.

`acpi_ex_load_op()` handles two source kinds. For `ACPI_TYPE_REGION`, it requires `ACPI_ADR_SPACE_SYSTEM_MEMORY`, lazily evaluates region arguments, byte-reads the table header with `acpi_ex_region_read()`, validates length, allocates a private buffer, and byte-reads the full table through the region handler path. For `ACPI_TYPE_BUFFER`, it validates header length and copies the table payload out of the buffer. In both cases it exits the interpreter, calls `acpi_tb_install_and_load_table()`, creates a DDB handle, initializes newly loaded objects, dereferences the temporary handle, and stores all-ones into the integer target on success.

`acpi_ex_unload_table()` warns that AML `Unload` is unsupported, validates the DDB handle shape, and still delegates to `acpi_tb_unload_table()` while invalidating the handle on success.

## Dependencies
- Table manager APIs from `actables.h`.
- Namespace lookup/initialization from `acnamesp.h`.
- Region dispatch from `acevents.h` through `acpi_ev_address_space_dispatch()`.
- Store semantics from the interpreter/execution layer.

## Integration points
- Region-backed reads depend on address-space handlers installed through the region/event subsystem.
- `exdebug.c` understands DDB handles via `ACPI_REFCLASS_TABLE`.
- Dynamic table loads feed new namespace content that later executor and event code consume.

## Risks
- Region-based loading intentionally avoids direct mappings and instead uses bytewise handler dispatch, which is slower but preserves handler semantics.
- The optional parameter store can fail after the table is loaded; the file attempts cleanup via `acpi_ex_unload_table()`, but unload itself is explicitly not fully supported.
- `Unload` is functionally discouraged in the source and should be treated as a weakly supported path.

## Test/build signals
- Good signals include successful table discovery/install, correct all-ones success values, rejection of non-system-memory regions for `Load`, and robust failures on invalid table lengths or malformed DDB handles.
