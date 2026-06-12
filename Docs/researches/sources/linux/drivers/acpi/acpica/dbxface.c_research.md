# Research: sources/linux/drivers/acpi/acpica/dbxface.c

## Purpose

`dbxface.c` exposes the AML debugger's external control surface to the rest of ACPICA. It manages debugger startup and teardown, breakpoint signaling, single-step behavior during AML execution, and the command loop used when execution pauses inside a method.

## Important APIs and Data Structures

- `acpi_initialize_debugger`, `acpi_terminate_debugger`, `acpi_set_debugger_thread_id`: exported lifecycle/thread-affinity entry points.
- `acpi_db_single_step`: main interpreter callback executed before AML opcodes run.
- `acpi_db_signal_break_point`: marks a breakpoint opcode hit and requests debugger single-step.
- `static acpi_db_start_command`: interactive loop that waits for the OSL frontend and dispatches debugger commands.
- `static acpi_db_get_display_op`: disassembler helper used to choose a larger ASL construct for display around predicates and nested expressions.
- `struct acpi_walk_state` and `union acpi_parse_object`: interpreter state and current opcode used throughout the stepping logic.
- Global debugger control flags such as `acpi_gbl_cm_single_step`, `acpi_gbl_step_to_next_call`, `acpi_gbl_abort_method`, and thread ID state.

## Control Flow

- `acpi_initialize_debugger` sets initial debug levels, scope, buffers, and command-loop flags, then either records the current thread ID or creates a dedicated debugger execution thread through the OSL for multi-threaded configurations.
- `acpi_db_single_step` first enforces thread affinity and method-abort checks, computes the current AML offset, and tests method or user breakpoints.
- It skips uninteresting opcode classes, optionally disassembles the current op or enclosing control construct, and prints predicate outcomes for `If`, `Else`, and `While`.
- If single-step is not enabled, execution continues immediately. If "step to next call" is enabled, only a method-call opcode will stop execution.
- Method calls are stepped over by disabling single-step in the callee and planting a temporary method breakpoint so control resumes after return.
- When execution must pause, the interpreter is exited, `acpi_db_start_command` runs the OSL-coordinated debugger command loop, and the interpreter is then re-entered.
- `acpi_terminate_debugger` stops the command loop, waits for worker threads if necessary, frees the debugger buffer, and disables debug output.

## Dependencies

- OSL debugger hooks: `acpi_os_notify_command_complete`, `acpi_os_wait_command_ready`, `acpi_os_initialize_debugger`, `acpi_os_execute`, `acpi_os_terminate_debugger`, `acpi_os_signal`.
- Interpreter entry/exit: `acpi_ex_exit_interpreter`, `acpi_ex_enter_interpreter`.
- Command dispatch: `acpi_db_command_dispatch`.
- Optional disassembly support: `acpi_dm_disassemble` when `ACPI_DISASSEMBLER` is enabled.
- Parser metadata: `acpi_ps_get_opcode_name`, opcode class information passed from the interpreter.

## Integration Points

- This is the boundary layer between the AML interpreter and the interactive debugger frontend.
- `dscontrol.c` feeds AML `Breakpoint` behavior into `acpi_db_signal_break_point`.
- `dbmethod.c`, `dbnames.c`, `dbstats.c`, and other debugger command files execute under the command loop entered by `acpi_db_start_command`.
- The exported lifecycle APIs are how ACPICA applications or kernels opt into debugger support.

## Risks

- Single-step logic manipulates global debugger flags and temporarily exits the interpreter, so thread-affinity mistakes or incomplete OSL coordination can produce confusing pauses or reentrancy issues.
- The file explicitly notes unresolved namespace-locking questions around the command loop.
- Method-call stepping is implemented via synthetic breakpoints, which is pragmatic but subtle and dependent on correct AML-offset bookkeeping.

## Test and Build Signals

- `acpi_initialize_debugger`, `acpi_terminate_debugger`, and `acpi_set_debugger_thread_id` are exported symbols, so link visibility is an important build signal.
- `ACPI_DISASSEMBLER` improves stepping output, and multi-threaded debugger operation depends on `DEBUGGER_MULTI_THREADED` configuration plus OSL support.
- Runtime signals are interactive: breakpoint messages, displayed AML ops, and successful transitions into and out of the debugger command loop.
