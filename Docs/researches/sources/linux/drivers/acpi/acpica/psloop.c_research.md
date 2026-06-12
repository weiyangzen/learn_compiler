# Research: sources/linux/drivers/acpi/acpica/psloop.c

## Purpose
`psloop.c` contains the parser’s main iterative AML parse loop. It repeatedly creates parse ops, fetches and attaches arguments, manages nested scopes, handles method restarts and control-flow predicates, and mediates the parser’s interaction with descending and ascending dispatcher callbacks.

## Important APIs/Data Structures
- `acpi_ps_parse_loop()` is the file’s main exported routine.
- The private `acpi_ps_get_arguments()` helper decodes the current opcode’s arguments and performs opcode-specific deferred-body handling for methods, buffers, packages, and `While`.
- It operates on `struct acpi_walk_state` and its embedded `struct acpi_parse_state`, including `arg_types`, `arg_count`, scope stack, and control-state stack.

## Control Flow
- On method restart, the loop first checks whether a suspended `If`/`While` predicate just completed, retrieves the predicate value through dispatcher helpers, and restores scope/argument state.
- In the main loop, it creates a parse object if needed, obtains arguments when the opcode template requires them, and pushes parser scope when complex child arguments remain to be processed.
- Once an opcode’s arguments are complete, it records deferred body lengths for region/create-field style opcodes, invokes the ascending callback, and finalizes the op through `acpi_ps_complete_op()`.
- Module-level execution has compatibility-specific error recovery: some parse or execution failures are logged and then skipped so the rest of the table can still load.
- If an `If`/`While` parse fails, the loop explicitly advances AML to skip the failed predicate body and optional `Else` package.

## Dependencies
- Includes parser, interpreter, dispatcher, AML-code, convert, and namespace headers because it coordinates all of those layers.
- Depends heavily on helpers from `psobject.c`, `psargs.c`, `psscope.c`, `psparse.c`, and dispatcher routines such as `acpi_ds_get_predicate_value()`.

## Integration Points
- This is the core runtime between raw AML bytes and the dispatcher’s semantic actions.
- It is used by table execution and control-method execution through `acpi_ps_parse_aml()`.
- Deferred parsing behavior for methods, buffers, and packages is a key integration point with namespace-load pass semantics.

## Risks
- The loop’s correctness depends on subtle ACPICA control statuses (`AE_CTRL_*`), making restart, break/continue, and method-call transitions easy to regress.
- Error-skipping logic for module-level code and control blocks deliberately favors forward progress over strict aborts; that can mask earlier corruption if not traced carefully.
- Parser state, AML pointer movement, and control-state stack updates are tightly coupled, so bugs often show up far from their origin.

## Test/Build Signals
- The file is densely instrumented with parser debug traces and explicit log messages when blocks are skipped.
- Comments explain why parsing is hand-written instead of generated, which signals that stack/memory behavior is an explicit design constraint.
- There are no direct tests here; validation comes from successful AML table load, method execution, and parser restart scenarios.
