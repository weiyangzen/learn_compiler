# Research: sources/linux/drivers/acpi/acpica/dscontrol.c

## Purpose

`dscontrol.c` implements dispatcher-side handling for AML control-flow opcodes: `If`, `Else`, `While`, `Return`, `Noop`, `Breakpoint`, `Break`, and `Continue`. It translates parse events into interpreter control statuses and maintains the control-state stack for nested conditionals and loops.

## Important APIs and Data Structures

- `acpi_ds_exec_begin_control_op`: pre-execution hook for control opcodes.
- `acpi_ds_exec_end_control_op`: post-execution hook that finalizes control semantics and return propagation.
- `union acpi_generic_state` / `struct acpi_control_state`: stack records used for predicate state, loop restart position, package end, opcode kind, and timeout.
- `struct acpi_walk_state`: owns the current control-state stack, result stack, return descriptor, and operand array.
- Status codes such as `AE_CTRL_TRUE`, `AE_CTRL_PENDING`, `AE_CTRL_TERMINATE`, `AE_CTRL_BREAK`, and `AE_CTRL_CONTINUE`.

## Control Flow

- Begin-hook handling for `While` checks whether the walk is looping back to an existing predicate start; if so, it reuses the current control state. Otherwise `If` and `While` allocate a new control-state record and push it on the walk-state stack.
- The pushed control state stores the predicate AML start, package end, opcode kind, and a timeout computed from `acpi_gbl_max_loop_iterations`.
- `Else` begin handling returns `AE_CTRL_TRUE` when the preceding `If` predicate evaluated true, causing the `Else` block to be skipped.
- End-hook handling for `If` records the last predicate value and pops the control-state record.
- `While` end handling either schedules another predicate evaluation via `AE_CTRL_PENDING` and `aml_last_while`, or pops the loop state when the predicate is false. It also enforces loop timeout detection.
- `Return` handling clears any implicit return, evaluates an explicit operand if present, resolves references to values where required, or reuses the top result object as the method return value. It then terminates the method with `AE_CTRL_TERMINATE`.
- `Breakpoint` signals the debugger and then calls the OSL.
- `Break` and `Continue` unwind nested non-while control states until a while-frame is found, update `aml_last_while`, and return the corresponding control status.

## Dependencies

- Control-state allocation helpers: `acpi_ut_create_control_state`, `acpi_ut_push_generic_state`, `acpi_ut_pop_generic_state`, `acpi_ut_delete_generic_state`.
- Operand/result helpers: `acpi_ds_create_operands`, `acpi_ex_resolve_to_value`, `acpi_ds_clear_implicit_return`.
- Debugger integration: `acpi_db_signal_break_point`.
- OSL integration: `acpi_os_get_timer`, `acpi_os_signal`.

## Integration Points

- This file is called by the dispatcher's parse/execution engine as AML control opcodes begin and end.
- Return-value handling feeds directly into `dsmethod.c`, which propagates `walk_state->return_desc` back to callers.
- Breakpoint handling bridges the interpreter to the debugger front-end implemented in `dbxface.c`.

## Risks

- Control-flow correctness depends on careful stack discipline; a mismatched push/pop or stale `aml_last_while` would corrupt nested conditional execution.
- Loop timeout is heuristic rather than semantic and can abort legitimate firmware loops on pathological timings.
- Return handling has to reconcile explicit returns, result-stack values, references, and implicit-return behavior, making it a subtle area for lifetime bugs.

## Test and Build Signals

- The strongest runtime signals are the emitted ACPICA control statuses consumed by the dispatcher.
- Debug builds can surface control-op tracing and breakpoint notifications.
- There are no dedicated unit tests in the file; correctness is exercised by control-method execution across ACPICA.
