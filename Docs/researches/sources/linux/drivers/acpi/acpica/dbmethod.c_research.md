# Research: sources/linux/drivers/acpi/acpica/dbmethod.c

## Purpose

`dbmethod.c` implements AML debugger commands that operate on control methods and other executable namespace objects. Its responsibilities are setting execution breakpoints, mutating live method arguments/locals for debugging, optional AML/ASL disassembly, and batch evaluation of predefined names or matching namesegs across the namespace.

## Important APIs and Data Structures

- `acpi_db_set_method_breakpoint`, `acpi_db_set_method_call_breakpoint`: debugger entry points that manipulate `struct acpi_walk_state` breakpoint fields and global stepping flags.
- `acpi_db_set_method_data`: writes a debugger-supplied integer into a method arg/local via `acpi_ds_store_object_to_local`, or directly overwrites an integer namespace node.
- `acpi_db_disassemble_aml`, `acpi_db_disassemble_method`: disassembler-facing helpers enabled by `ACPI_DISASSEMBLER`.
- `acpi_db_evaluate_object`: central helper for debugger-side execution of one namespace object through `acpi_evaluate_object`.
- `struct acpi_walk_state`: provides current AML position, parser state, locals/arguments, and debugger breakpoint fields.
- `struct acpi_namespace_node` and `union acpi_operand_object`: method nodes and attached method/integer objects.
- `struct acpi_db_execute_walk`: context used by namespace walkers to count and filter batch executions.

## Control Flow

- Breakpoint setting paths parse user input, validate that a method is active, compute AML offsets from the current parse op, and store either `user_breakpoint` or `acpi_gbl_step_to_next_call`.
- `acpi_db_set_method_data` uppercases the target class, converts the incoming hex value, locates the current walk state from `acpi_gbl_current_walk_list`, creates an integer operand object, and stores it into an arg/local slot. For `N`, it resolves a namespace node and writes directly into an attached integer object.
- `acpi_db_disassemble_method` resolves a method node, creates a temporary parse root and walk state, parses the full AML in load-pass style with disassembly flags, expands deferred ops, disassembles the parse tree, then deletes the temporary namespace subtree and releases the temporary owner ID.
- `acpi_db_evaluate_object` fetches object info to determine method parameter count, synthesizes default integer arguments for methods, toggles `acpi_gbl_method_executing`, calls `acpi_evaluate_object`, and dumps any returned external object.
- `acpi_db_evaluate_predefined_names` and `acpi_db_evaluate_all` drive `acpi_walk_namespace` with walker callbacks that filter either on predefined-name metadata or a trailing nameseg match, then call `acpi_db_evaluate_object`.

## Dependencies

- ACPICA namespace services: `acpi_db_convert_to_node`, `acpi_ns_get_external_pathname`, `acpi_walk_namespace`.
- Dispatcher/interpreter services: `acpi_ds_get_current_walk_state`, `acpi_ds_store_object_to_local`, `acpi_evaluate_object`.
- Parser/disassembler services: `acpi_ps_create_scope_op`, `acpi_ds_init_aml_walk`, `acpi_ps_parse_aml`, `acpi_dm_disassemble`, `acpi_dm_parse_deferred_ops`.
- Predefined-name metadata: `acpi_ut_match_predefined_method`, `acpi_get_object_info`.
- Global debugger state: `acpi_gbl_method_executing`, `acpi_gbl_step_to_next_call`.

## Integration Points

- Called from the AML debugger command dispatcher for method-centric commands such as breakpoint, set, disassemble, and evaluate/all.
- Relies on `dsmthdat.c` storage semantics when mutating args/locals, so debugger writes follow the same reference-management rules as AML `Store`.
- Shares execution-state signaling with `dbxface.c`; `acpi_gbl_method_executing` informs debugger frontends that evaluation is in progress.
- Batch predefined-name evaluation overlaps with `dbtest.c`, but `dbmethod.c` uses simpler default integer arguments while `dbtest.c` attempts spec-shaped argument types.

## Risks

- `acpi_db_set_method_data` can mutate a live frame or integer namespace object without higher-level semantic validation, so it can perturb control-flow and hardware-facing AML execution.
- `acpi_db_evaluate_object` synthesizes default method parameters, which is useful for probing but can produce side effects or misleading failures for methods expecting complex argument shapes.
- `acpi_db_disassemble_method` creates and later tears down temporary namespace content owned by a temporary owner ID; incorrect cleanup here would leak namespace state.
- Breakpoint offset validation is minimal and user-driven; a stale or incorrect AML offset can stop execution in surprising places.

## Test and Build Signals

- Large portions of disassembly support are gated by `ACPI_DISASSEMBLER`.
- The file is clearly debugger-only (`_COMPONENT ACPI_CA_DEBUGGER`) and primarily emits traces via `acpi_os_printf`, so its runtime signal is interactive output rather than automated test assertions.
- Successful paths are observable through namespace walk counts, returned exception strings from `acpi_format_exception`, and dumped external objects after `acpi_evaluate_object`.
