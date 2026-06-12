# Research: sources/linux/drivers/acpi/acpica/dsdebug.c

## Purpose

`dsdebug.c` provides dispatcher-side method stack diagnostics used when AML execution fails. It prints full namespace pathnames, the stack of nested executing methods, and, when available, the currently failing ASL statement.

## Important APIs and Data Structures

- `acpi_ds_dump_method_stack`: public failure-dump entry point.
- `static acpi_ds_print_node_pathname`: helper that allocates and prints a node's full pathname.
- `struct acpi_walk_state`, `struct acpi_thread_state`: carry the active method stack and current parse op.
- `union acpi_operand_object *method_desc`: used to stop tracing on methods as the stack is reported.

## Control Flow

- The file only compiles its main implementation when `ACPI_DEBUG_OUTPUT` or `ACPI_DEBUGGER` is enabled; otherwise `acpi_ds_dump_method_stack` becomes a stub.
- The pathname helper allocates a local pathname buffer via `acpi_ns_handle_to_pathname`, prints an optional prefix plus the path and node pointer, and frees the buffer.
- `acpi_ds_dump_method_stack` ignores control exceptions, deferred-op execution, and absent thread contexts.
- On a real failure, it prints the exception and current method pathname, then walks `thread->walk_state_list` from the current walk outward.
- For the current frame, it temporarily null-terminates the parse-op sibling chain and optionally disassembles the failing ASL statement when the disassembler is enabled and the frame is not module-level code.
- For older frames, it prints that the current frame was reached by a call to the previous method.

## Dependencies

- Namespace pathname service: `acpi_ns_handle_to_pathname`.
- Optional disassembler: `acpi_dm_disassemble` when `ACPI_DISASSEMBLER` is present.
- Method tracing hooks: `acpi_ex_stop_trace_method`.
- Dispatcher/runtime metadata: `walk_state->thread`, `walk_state->method_node`, `thread->walk_state_list`.

## Integration Points

- Called from `dsmethod.c` after method errors, before optional debugger-specific locals/args dumping from `dbobject.c`.
- Acts as the dispatcher-side analogue to debugger method-info dumps, providing call-stack context even when the interactive debugger is absent.

## Risks

- The method-invocation parse subtree for older callers is already deleted, so only partial historical context is available.
- Diagnostic output quality depends on `walk_state` and `thread` lists being intact at failure time.
- The feature is compile-time gated; production builds without debug output lose this visibility entirely.

## Test and Build Signals

- `ACPI_DEBUG_OUTPUT` or `ACPI_DEBUGGER` controls whether the real implementation exists.
- `ACPI_DISASSEMBLER` improves failure reports by showing the current ASL statement.
- Successful runtime behavior is visible as formatted exception/method-stack dumps on AML failures.
