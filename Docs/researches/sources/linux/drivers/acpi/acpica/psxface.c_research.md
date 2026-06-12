# Research: sources/linux/drivers/acpi/acpica/psxface.c

## Purpose
`psxface.c` exposes parser/execution entry points to the rest of ACPICA. It enables debug tracing for control methods, executes one control method through the parser/interpreter pipeline, executes table AML as a pseudo-method during table load, and manages temporary reference ownership for method parameter objects.

## Important APIs/Data Structures
- `acpi_debug_trace()` updates global method-trace settings under the namespace mutex.
- `acpi_ps_execute_method()` is the main control-method execution entry point.
- `acpi_ps_execute_table()` parses and executes a table image using the same parser machinery but different walk-state setup.
- The private `acpi_ps_update_parameter_list()` increments or decrements references on the internal argument object array stored in `struct acpi_evaluate_info`.
- The file coordinates `struct acpi_evaluate_info`, `struct acpi_walk_state`, and synthetic root parse ops created by `acpi_ps_create_scope_op()`.

## Control Flow
- Method execution validates the incoming node/info, checks the DSDT header, begins method execution through dispatcher concurrency control, and increments references on incoming parameters because the caller still owns them.
- It then creates a root scope op and walk state, initializes AML walking, handles special internal-only methods directly through the embedded implementation callback, optionally seeds an implicit integer-zero return object for interpreter slack, and finally runs `acpi_ps_parse_aml()`.
- After parsing/execution, it deletes the parse tree, drops the temporary parameter references, and reports `AE_CTRL_RETURN_VALUE` when the method produced a return object.
- Table execution follows a similar path but pushes the load scope when a non-root target node is supplied and executes under explicit interpreter enter/exit around `acpi_ps_parse_aml()`.

## Dependencies
- Includes parser, dispatcher, interpreter, table, and namespace headers.
- Depends on dispatcher/walk-state helpers such as `acpi_ds_begin_method_execution()`, `acpi_ds_create_walk_state()`, `acpi_ds_init_aml_walk()`, `acpi_ds_scope_stack_push()`, and `acpi_ds_terminate_control_method()`.
- Uses parse helpers from `psutils.c`, `psparse.c`, and `pswalk.c`.

## Integration Points
- This file is the top-level bridge from namespace evaluation into parser-driven method or table execution.
- Internal-only methods, module-level table execution, implicit-return compatibility, and parameter-reference ownership are all policy decisions centralized here.
- `acpi_evaluate_object()` in `nsxfeval.c` reaches real AML execution through this layer.

## Risks
- Cleanup spans dispatcher state, parser scope state, parse-tree memory, and parameter references; omissions can leak walk states or operand objects.
- The code relies on `parse_aml` deleting the walk state in normal paths, so ownership is intentionally asymmetric and easy to misunderstand.
- Interpreter-slack implicit returns improve compatibility but can hide missing explicit returns from firmware.
- Table execution and method execution look similar but differ in scope and locking details; accidental convergence could break one path.

## Test/Build Signals
- Trace hooks, DSDT-header checks, and explicit comments about Windows compatibility provide strong runtime and maintenance signals.
- The presence of both method and table execution front doors indicates this file is used in both steady-state method evaluation and table-load phases.
- There are no embedded tests; validation comes from successful control-method execution, table load, and debug tracing behavior.
