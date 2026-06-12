# Research: sources/linux/drivers/acpi/acpica/dswstate.c

## Purpose
`dswstate.c` owns dispatcher walk-state lifecycle and its internal stacks. It provides result-stack management, operand/object-stack primitives, thread-local walk-state chaining, AML-walk initialization, and final walk-state teardown. Other dispatcher files assume these storage and lifetime rules are correct.

## Important APIs And Data Structures
- Result stack: `acpi_ds_result_push()`, `acpi_ds_result_pop()`, plus internal frame helpers `acpi_ds_result_stack_push()` and `acpi_ds_result_stack_pop()`.
- Operand/object stack: `acpi_ds_obj_stack_push()`, `acpi_ds_obj_stack_pop()`, `acpi_ds_obj_stack_pop_and_delete()`.
- Walk-state/thread stack: `acpi_ds_get_current_walk_state()`, `acpi_ds_push_walk_state()`, `acpi_ds_pop_walk_state()`.
- Walk-state lifecycle: `acpi_ds_create_walk_state()`, `acpi_ds_init_aml_walk()`, `acpi_ds_delete_walk_state()`.
- Core data structures are `struct acpi_walk_state`, `struct acpi_thread_state`, parser-state scopes, and `union acpi_generic_state` frames for result, control, and scope stacks.

## Control Flow
Result management is frame-based. `acpi_ds_result_push()` checks whether the current frame is full, extends the stack when needed, then stores the result object in the active frame and bumps `result_count`. `acpi_ds_result_pop()` validates consistency between `results`, `result_count`, and `result_size`, returns the top object, clears the slot, and removes a frame when the last object in that frame is popped.

Operand/object stack helpers are simpler. `acpi_ds_obj_stack_push()` appends a raw object pointer to `walk_state->operands[]`, guarding against overflow. `acpi_ds_obj_stack_pop()` clears a requested number of entries without dereferencing them. `acpi_ds_obj_stack_pop_and_delete()` is the cleanup variant that removes references on the popped operands.

Thread-local walk-state chaining is a singly linked stack. `acpi_ds_push_walk_state()` inserts a walk state at the head of `thread->walk_state_list`, and `acpi_ds_pop_walk_state()` removes the current head while preserving the `next` link as an indicator that a parent walk state exists.

Lifecycle begins with `acpi_ds_create_walk_state()`, which allocates and zeroes a `struct acpi_walk_state`, installs basic owner/method/thread/origin metadata, initializes method-local data, and optionally pushes the new walk state onto the thread list. `acpi_ds_init_aml_walk()` then seeds the parser state, start/end AML pointers, callback set, parameter list, and initial namespace scope. If a method node is provided, it marks the walk as `ACPI_WALK_METHOD`, pushes the method scope, and initializes the method arguments. Otherwise it derives the starting namespace node by scanning upward from the starting parse op.

`acpi_ds_delete_walk_state()` is the final cleanup routine. It validates descriptor type, cleans parser scopes if still present, walks and frees all control-state, scope-state, and result-state linked lists, and finally frees the walk-state object itself.

## Dependencies
- Parser-state initialization and cleanup from the parser layer.
- Method-data helpers for args/locals initialization.
- Generic-state allocation helpers and object/type debug utilities.
- Callback installation via `acpi_ds_init_callbacks()` in `dswload.c`.

## Integration Points
- Every parse/load/execute AML walk depends on this file for state allocation and initialization.
- Result-stack helpers are called from execution utilities and opcode dispatch in `dsutils.c` and `dswexec.c`.
- Scope-stack state initialized here is manipulated by `dswscope.c`.
- Thread-state chaining supports nested method execution and control transfers.

## Risks
- Stack accounting bugs would manifest as hard-to-debug interpreter corruption because nearly all higher-level dispatcher code assumes counts and frame sizes are trustworthy.
- `acpi_ds_obj_stack_pop_and_delete()` indexes by pop count rather than current operand index, so callers must use it with the expected ACPICA operand-stack discipline.
- `acpi_ds_init_aml_walk()` has to keep parser AML pointers valid even when `aml_length` is zero; the explicit guard there reflects prior undefined-behavior risk.
- Teardown is intentionally forgiving of leaked parser scopes and still cleans them up, which is useful for robustness but can hide upstream lifetime bugs.

## Test/Build Signals
- Errors explicitly report stack overflow, underflow, inconsistent result-stack state, and invalid walk-state descriptors.
- Valuable tests include deeply nested result-producing expressions, nested method calls, abnormal exits that force cleanup, and zero-length AML edge cases.
- This file is core dispatcher infrastructure and is not meaningfully partitioned by feature guards.
