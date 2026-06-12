# Research: sources/linux/drivers/acpi/acpica/dswscope.c

## Purpose
`dswscope.c` is the dispatcher’s scope-stack utility file. It provides the small but critical primitives used to track current namespace scope while loading or executing AML, ensuring name lookups and object creation are rooted at the correct node.

## Important APIs And Data Structures
- `acpi_ds_scope_stack_clear()` frees the entire walk-state scope stack.
- `acpi_ds_scope_stack_push()` allocates and pushes a new scope frame.
- `acpi_ds_scope_stack_pop()` removes the current scope frame.
- `struct acpi_walk_state` fields `scope_info` and `scope_depth` are updated by every routine in the file.
- Scope frames are represented as `union acpi_generic_state` objects with descriptor type `ACPI_DESC_TYPE_STATE_WSCOPE`, carrying both the namespace node and the object type that opened the scope.

## Control Flow
`acpi_ds_scope_stack_push()` validates the target node and object type, allocates a generic state object, fills in the scope node and type, increments scope depth, logs the transition from old scope to new scope, and links the frame at the head of `walk_state->scope_info`.

`acpi_ds_scope_stack_pop()` removes the head frame, reports underflow if none exists, decrements the scope depth, logs the transition to the new current scope, and frees the popped frame.

`acpi_ds_scope_stack_clear()` is the broad cleanup path used when a walk state is being torn down or reset. It repeatedly pops and deletes frames until no scope information remains.

## Dependencies
- Generic-state allocation and push/pop utilities from ACPICA common support.
- Type-name and node-name debug helpers from `accommon.h`.
- Walk-state ownership in the dispatcher core.

## Integration Points
- Used by load-pass and execution callbacks in `dswload.c`, `dswload2.c`, and `dswexec.c`.
- Invoked during walk-state initialization in `dswstate.c`.
- Correct scope management here is a prerequisite for namespace lookups throughout dispatcher and interpreter code.

## Risks
- The API is tiny, so correctness depends on every caller balancing pushes and pops exactly; underflow indicates higher-level parse/execution control bugs.
- Scope type is logged and stored even if invalid, with only a warning, so callers can still propagate questionable state.
- Clearing the full stack removes even the root scope frame; callers must know whether that is appropriate for the current teardown point.

## Test/Build Signals
- Runtime signals are mostly debug traces and explicit `AE_STACK_UNDERFLOW` / `AE_BAD_PARAMETER` returns.
- Regression coverage should exercise nested scopes in both load and execute passes, malformed scope targets, and walk-state teardown after abnormal parse or execution exits.
- No special feature guards exist in this file; it is a core dispatcher utility.
