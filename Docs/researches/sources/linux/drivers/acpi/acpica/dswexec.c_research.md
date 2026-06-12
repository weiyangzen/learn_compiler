# Research: sources/linux/drivers/acpi/acpica/dswexec.c

## Purpose
`dswexec.c` is the dispatcher’s execution-phase callback implementation for AML parse-tree walks. It bridges parsed AML ops to interpreter opcode handlers, manages predicate evaluation for control flow, creates runtime operands, handles method invocations and object-creation opcodes, and coordinates cleanup/error routing back through ACPICA’s method-execution machinery.

## Important APIs And Data Structures
- `acpi_ds_get_predicate_value()` converts control predicates into boolean execution state.
- `acpi_ds_exec_begin_op()` is the descending callback for execution walks.
- `acpi_ds_exec_end_op()` is the ascending callback where most execution work happens.
- `acpi_gbl_op_type_dispatch[]` maps AML execution-op types to interpreter routines such as `acpi_ex_opcode_*`.
- `struct acpi_walk_state` carries current op, opcode metadata, operand/result stacks, control-state stack, method state, and transfer status.
- AML opcode metadata from `acpi_ps_get_opcode_info()` drives classification into control, execute, create, method-call, and named-object paths.

## Control Flow
`acpi_ds_exec_begin_op()` runs while descending the parse tree. If no parse op exists yet, it delegates to `acpi_ds_load2_begin_op()` to create or recover one, then fixes scope state for newly opened named scopes. It also marks the start of an `If`/`While` predicate by updating `walk_state->control_state` and, for named-object declarations encountered during method execution, either inserts the temporary namespace object via `acpi_ds_load2_begin_op()` or pushes a `Scope` directly.

`acpi_ds_get_predicate_value()` is the control-flow helper for predicate completion. It acquires the predicate result either from the result stack or by creating/resolving operand zero, converts it to an integer, truncates for 32-bit tables when necessary, and stores the boolean decision into the active control state. False predicates return `AE_CTRL_FALSE`, which higher-level control execution uses to skip blocks.

`acpi_ds_exec_end_op()` does the real dispatch on ascent. It resets per-op walk-state fields, optionally single-steps through the AML debugger, then switches on opcode class and type. Argument-class namepaths are evaluated directly. Execute-class opcodes build operands with `acpi_ds_create_operands()`, resolve them unless flagged otherwise, and dispatch to the appropriate interpreter entry from `acpi_gbl_op_type_dispatch`. Regardless of success, operands are then cleared, and any result object is pushed onto the result stack.

Special cases dominate the non-generic paths. Control opcodes route to `acpi_ds_exec_end_control_op()`. Method-call ops either become method references when embedded in package declarations or are converted into `AE_CTRL_TRANSFER` after argument creation and resolution so the dispatcher can suspend the current walk and execute the callee. Create-field and create-object opcodes hand off to second-pass loader helpers plus buffer/package/region evaluators. Named object creation during runtime also flows through load-pass-two routines so method-local namespace objects are created consistently.

Errors funnel through `acpi_ds_method_error()`, which centralizes method-status normalization for the dispatcher.

## Dependencies
- Dispatcher utilities from `dsutils.c`, load-pass-two callbacks from `dswload2.c`, and scope-stack support from `dswscope.c`.
- Interpreter opcode and object-creation helpers from `acinterp.h`.
- Parser/opcode metadata services from `acparser.h` and `amlcode.h`.
- Optional `ACPI_EXEC_APP` hooks for acpi_exec initialization-file support.

## Integration Points
- Acts as the execution-pass callback pair installed by `acpi_ds_init_callbacks()` in `dswload.c`.
- Drives interpreter opcode handlers and method-call transfers.
- Consumes namespace objects built during load passes and updates scope state as execution traverses named objects.
- Interacts with debugger support via `acpi_db_single_step()` and result display paths.

## Risks
- The boundary between package-contained method references and actual method invocations is narrow; regressions here change AML semantics.
- Operand resolution exceptions are selectively suppressed for known compatibility cases such as `Store(LocalX, LocalX)` on uninitialized locals.
- Scope-pop behavior when executing ops created lazily through `load2_begin_op()` is fragile because it depends on synchronized parser and namespace state.
- Incorrect `AE_CTRL_TRANSFER` handling would corrupt nested method execution or leave operand stacks in inconsistent states.

## Test/Build Signals
- Debug traces and `ACPI_EXCEPTION` sites clearly expose operand-resolution failures, predicate conversion issues, and opcode misclassification.
- Strong regression targets include nested `If`/`While`, method recursion/transfer, package-embedded method references, dynamic named-object creation during method execution, and create-field/create-package opcodes.
- `ACPI_EXEC_APP` builds enable extra initialization-file behavior, so acpi_exec test coverage matters for those guarded code paths.
