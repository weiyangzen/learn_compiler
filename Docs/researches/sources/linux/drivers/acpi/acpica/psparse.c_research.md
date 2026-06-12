# Research: sources/linux/drivers/acpi/acpica/psparse.c

## Purpose
`psparse.c` hosts top-level parser state transitions that are larger than a single opcode decode. It provides opcode sizing/peeking helpers, deletes or replaces completed parse subtrees when parse-tree deletion is enabled, converts callback control statuses into parser-state movements, and runs the overall AML parse/execute walk loop across nested method invocations.

## Important APIs/Data Structures
- `acpi_ps_get_opcode_size()` and `acpi_ps_peek_opcode()` are low-level AML stream helpers.
- `acpi_ps_complete_this_op()` removes a completed parse subtree and may replace it with a placeholder return-value op when the parent still needs a semantic placeholder.
- `acpi_ps_next_parse_state()` interprets `AE_CTRL_*` statuses into AML pointer and walk-state changes.
- `acpi_ps_parse_aml()` is the file’s main exported driver for iterative parsing and nested control-method execution.
- It coordinates `struct acpi_walk_state`, `struct acpi_thread_state`, and parser scope/control stacks.

## Control Flow
- Completion logic first checks whether parse-tree deletion is active; if so, it may unlink the current op from its parent, synthesize replacement placeholder ops for create/named-object contexts, and then delete the subtree.
- `acpi_ps_next_parse_state()` centralizes transitions for `RETURN`, `BREAK`, `CONTINUE`, predicate results, pending method calls, and generic callback statuses, updating AML pointers and walk-state fields accordingly.
- `acpi_ps_parse_aml()` creates a thread state, installs the initial walk state, and then loops until no walk state remains. Each iteration runs `acpi_ps_parse_loop()`, handles nested method transfers via `acpi_ds_call_control_method()`, reports or converts method errors, and unwinds finished walk states.
- Final cleanup clears scope stacks, terminates control methods, releases all mutexes held by the thread, drops implicit return objects or method results when needed, and restores the previous global walk-list pointer.

## Dependencies
- Includes parser, dispatcher, AML-code, interpreter, and namespace headers.
- Depends on `psloop.c` for the actual per-op parse loop, `pswalk.c` for subtree deletion, and dispatcher/interpreter helpers such as `acpi_ds_call_control_method()`, `acpi_ds_delete_walk_state()`, and `acpi_ex_release_all_mutexes()`.

## Integration Points
- This file is the parser/orchestrator bridge that lets ACPICA parse and execute nested methods without C recursion.
- Table execution and method execution both reach this logic through `psxface.c`.
- Placeholder return-value ops created here allow later interpreter stages to preserve operand positions even after parse subtrees are deleted.

## Risks
- Control-status handling is subtle and global. A wrong state transition here can break return propagation, loop control, or nested method dispatch.
- Parse-tree deletion and placeholder replacement mix structural surgery with memory management; bugs can corrupt parent argument chains.
- Cleanup spans parser scopes, dispatcher walk states, thread state, method state, mutexes, and object references, so failures are hard to localize.

## Test/Build Signals
- The file is densely instrumented with debug output and exception formatting, reflecting its role as parse-engine control logic.
- Comments explicitly describe non-recursive nested method handling, which is a key architectural signal.
- There are no direct tests, so regression signals come from method execution, error-unwind correctness, and parser trace behavior.
