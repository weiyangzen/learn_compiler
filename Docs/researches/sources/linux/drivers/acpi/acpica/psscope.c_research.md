# Research: sources/linux/drivers/acpi/acpica/psscope.c

## Purpose
`psscope.c` manages the parser’s scope stack. It is responsible for creating the root parse scope, pushing and popping nested opcode scopes as arguments are parsed, determining when a scope is complete, and cleaning up remaining scope state after parse termination.

## Important APIs/Data Structures
- `acpi_ps_init_scope()` creates the initial root parse-scope state.
- `acpi_ps_push_scope()` allocates and pushes a new parser scope describing the current op, remaining argument list, argument count, and package bounds.
- `acpi_ps_pop_scope()` restores the previous parse scope and returns the associated op and argument metadata.
- `acpi_ps_has_completed_scope()` decides whether the current scope is done based on AML position or argument count.
- `acpi_ps_cleanup_scope()` destroys every remaining generic scope state.

## Control Flow
- Initialization allocates a `union acpi_generic_state`, tags it as `ACPI_DESC_TYPE_STATE_RPSCOPE`, and seeds package and argument-end pointers from `parser_state->aml_end`.
- Pushing a scope records the current op plus remaining-argument metadata and sets `arg_end` either to the package end for variable-argument scopes or to `ACPI_MAX_PTR` for single-argument scopes.
- Popping only removes a scope when there is an older scope beneath it; otherwise it reports an empty parse stack by returning `NULL`/zeroes.
- Cleanup simply pops and deletes every remaining scope object, which is used during abnormal parse termination as well as normal teardown.

## Dependencies
- Depends on generic-state allocation and stack helpers from ACPICA utility code via `accommon.h`.
- Uses parser-state structures from `acparser.h`.

## Integration Points
- The main parse loop and completion logic in `psloop.c` and `psobject.c` rely on these helpers for every nested AML construct.
- Scope metadata such as `pkg_end` and `arg_end` is what lets AML parsing bound variable-length packages correctly.

## Risks
- Incorrect `arg_end` or `pkg_end` bookkeeping would cause downstream AML pointer movement bugs that appear as unrelated parse failures.
- The distinction between root scope and nested scopes is encoded by descriptor type and by whether a next scope exists; misuse can cause under-pop or over-pop behavior.
- Cleanup must run on all error paths or generic-state leaks will accumulate during failed parses.

## Test/Build Signals
- The file is small but central, and every routine is wrapped with ACPICA trace/debug hooks.
- It has no test code of its own; practical coverage comes from any nontrivial AML parse that pushes and pops nested scopes.
- The explicit root-scope versus parse-scope descriptor typing is a useful maintenance signal for stack-discipline debugging.
