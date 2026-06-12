# Research: sources/linux/drivers/acpi/acpica/dsmethod.c

## Purpose

`dsmethod.c` is the main dispatcher-side control-method management file. It handles method auto-serialization analysis, method-entry locking and ownership, nested method invocation, method restart after a call returns, method termination cleanup, and method-level error handling.

## Important APIs and Data Structures

- `acpi_ds_auto_serialize_method`, `static acpi_ds_detect_named_opcodes`: parse a method to determine whether it should be serialized.
- `acpi_ds_method_error`: central method-failure handler.
- `acpi_ds_begin_method_execution`: acquires per-method serialization state and owner IDs.
- `acpi_ds_call_control_method`: transfers execution into a called AML method.
- `acpi_ds_restart_control_method`: resumes a caller and processes a callee return value.
- `acpi_ds_terminate_control_method`: deletes method-created state and releases ownership/mutexes on exit.
- `static acpi_ds_create_method_mutex`: lazy constructor for per-method mutex objects.
- Core structures: `struct acpi_walk_state`, `struct acpi_thread_state`, `struct acpi_namespace_node`, `union acpi_operand_object` method descriptors, `struct acpi_evaluate_info`.

## Control Flow

- Auto-serialization allocates a synthetic method root op, creates a walk state, initializes an AML walk over the method body, and sets `acpi_ds_detect_named_opcodes` as the descending callback. The scan terminates as soon as a named/create/field opcode is found and marks the method serialized with sync-level suppression.
- `acpi_ds_method_error` ignores success/control statuses, optionally calls a global exception handler outside the interpreter, clears any implicit return, and on persistent failure dumps the method stack and, when the debugger is present, locals/arguments.
- `acpi_ds_begin_method_execution` enforces the reentrancy limit, lazily creates a mutex for serialized methods, checks sync-level ordering, acquires the mutex when needed, allocates an owner ID on first concurrent entry, and increments `thread_count`.
- `acpi_ds_call_control_method` validates argument counts against `param_count`, calls begin-execution, creates a nested walk state, packages caller operands into `acpi_evaluate_info`, initializes execution of the callee AML, clears caller operands, records nesting/pathname metadata, and optionally dispatches internal-only methods directly.
- `acpi_ds_restart_control_method` receives the callee return object, pushes it to the caller result stack when needed, preserves it as the caller's `return_desc`, or routes it through optional implicit-return support.
- `acpi_ds_terminate_control_method` deletes all local/arg data, removes temporary namespace objects created by the method when appropriate, releases serialized-method mutex state, decrements `thread_count`, optionally converts `SERIALIZED_PENDING` methods into permanently serialized ones, and releases the owner ID when the last thread exits.

## Dependencies

- Parser/walk setup: `acpi_ps_alloc_op`, `acpi_ps_set_name`, `acpi_ds_create_walk_state`, `acpi_ds_init_aml_walk`, `acpi_ps_parse_aml`, `acpi_ps_delete_parse_tree`.
- Interpreter synchronization and tracing: `acpi_ex_system_wait_mutex`, `acpi_ex_start_trace_method`, `acpi_ex_stop_trace_method`, `acpi_ex_exit_interpreter`, `acpi_ex_enter_interpreter`.
- Method-frame utilities: `acpi_ds_method_data_delete_all`, `acpi_ds_clear_operands`, `acpi_ds_result_push`, `acpi_ds_do_implicit_return`, `acpi_ds_clear_implicit_return`.
- Namespace cleanup: `acpi_ns_delete_namespace_subtree`, `acpi_ns_delete_namespace_by_owner`.
- Owner/mutex utilities: `acpi_ut_allocate_owner_id`, `acpi_ut_release_owner_id`, `acpi_os_create_mutex`, `acpi_os_release_mutex`.

## Integration Points

- This file is the hub between the parser, interpreter, namespace manager, and debugger for control-method execution.
- `dscontrol.c` supplies the return descriptor and control statuses that methods eventually propagate through the restart/termination paths here.
- `dsmthdat.c` provides method-frame storage and cleanup semantics used on entry and exit.
- `dsinit.c` invokes auto-serialization analysis during table-load initialization.

## Risks

- Method lifetime rules are subtle: ownership, mutex depth, implicit returns, temporary namespace cleanup, and nested walk-state management must all align.
- Auto-serialization can change method semantics to preserve correctness under concurrency, but it intentionally ignores real sync-level design when auto-generated.
- The `SERIALIZED_PENDING` conversion path only commits when the last thread exits, so concurrency bugs can be timing-sensitive and difficult to reproduce.

## Test and Build Signals

- Debug and tracing builds provide rich signals through method-start/stop traces, nested-call logging, and failure dumps.
- Runtime evidence of correctness includes proper argument-count validation, successful recursive/nested method calls, and cleanup of temporary namespace objects after method exit.
- The debugger-specific locals/args dump in `acpi_ds_method_error` is compiled only when `ACPI_DEBUGGER` is enabled.
