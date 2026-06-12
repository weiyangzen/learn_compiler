# Research: sources/linux/drivers/acpi/acpica/dsutils.c

## Purpose
`dsutils.c` provides shared dispatcher-side execution utilities: implicit-return tracking, result-liveness checks, operand creation and cleanup, control-method argument resolution, and direct namepath evaluation. It is the glue between parse-tree walking in the dispatcher and value/object mechanics in the interpreter and namespace layers.

## Important APIs And Data Structures
- Implicit return helpers: `acpi_ds_clear_implicit_return()` and `acpi_ds_do_implicit_return()`.
- Result-usage helpers: `acpi_ds_is_result_used()` and `acpi_ds_delete_result_if_not_used()`.
- Operand-stack helpers: `acpi_ds_create_operand()`, `acpi_ds_create_operands()`, `acpi_ds_resolve_operands()`, `acpi_ds_clear_operands()`.
- Data-object evaluation helpers in this file include `acpi_ds_evaluate_name_path()` and supporting logic for node creation/evaluation.
- `struct acpi_walk_state` is the main carrier for `operands[]`, `num_operands`, `result_obj`, `implicit_return_obj`, scope info, deferred-node context, and opcode metadata.
- `union acpi_parse_object`, `union acpi_operand_object`, and namespace nodes are repeatedly converted between parse, namespace, and runtime forms.

## Control Flow
The file’s first control path manages implicit returns. When interpreter slack is enabled, `acpi_ds_do_implicit_return()` records the latest result object on the walk state and removes any stale prior value unless the same object is bubbling upward. `acpi_ds_clear_implicit_return()` is the cleanup side of that mechanism.

Result-use decisions run through `acpi_ds_is_result_used()`. It first records the candidate result as a possible implicit return, then inspects the parent AML opcode class to decide whether the parent will consume the value. Control predicates, return statements, named-object constructors such as `Package`, `Buffer`, `Region`, and various create opcodes are handled specially. `acpi_ds_delete_result_if_not_used()` uses that classification to pop and dereference dead results immediately.

Operand creation starts in `acpi_ds_create_operand()`. Namepath arguments are parsed into strings, looked up in the namespace using either load-pass or execute lookup modes depending on the parent opcode, and translated into operand objects or namespace-node references. Deferred opcodes such as buffer-field creation get bespoke handling to reuse the existing deferred node instead of re-looking it up in the current scope. Non-namepath arguments are built through `acpi_ds_build_internal_object()`. The created object is then pushed on the walk-state operand stack.

`acpi_ds_create_operands()` walks sibling parse args and repeatedly calls `acpi_ds_create_operand()`. After creation, `acpi_ds_resolve_operands()` resolves method-call arguments by value where required, while preserving pass-by-reference semantics for method locals/args where ACPICA expects references. `acpi_ds_clear_operands()` is the always-run cleanup path that drops operand references and zeros the stack slots.

`acpi_ds_evaluate_name_path()` handles standalone namepath argument ops during execution. It resolves the referenced node or object, distinguishes control-method invocations from simple references, and sets `walk_state->result_obj` when a concrete value should become the current result.

## Dependencies
- Parse/opcode services from `acparser.h` and `amlcode.h`.
- Interpreter services from `acinterp.h`, especially name-string decoding and operand/value resolution.
- Namespace services from `acnamesp.h` for lookups, errors, and object attachment.
- Debug/error infrastructure via `accommon.h` and `acdebug.h`.

## Integration Points
- Called heavily from `dswexec.c` during opcode execution and method-call setup.
- Depends on result-stack operations from `dswstate.c`.
- Relies on namespace objects created in `dswload.c` and `dswload2.c`.
- Feeds interpreter opcode handlers with fully created and, when appropriate, resolved operand arrays.

## Risks
- The split between load-pass lookup mode and execute lookup mode is easy to get wrong; a bad mode would either create names too late or fail valid runtime references.
- Implicit-return support is intentionally non-spec behavior guarded by interpreter slack, so changes here risk compatibility regressions with firmware that depends on ACPICA’s relaxed behavior.
- Deferred-node handling for field creation is scope-sensitive and easy to regress if argument positions or opcode classes change.
- Result-deletion logic depends on correct parent-op classification; mistakes lead to leaks or use-after-free on result objects.

## Test/Build Signals
- Rich runtime diagnostics exist through `ACPI_ERROR`, `ACPI_ERROR_NAMESPACE`, and dispatcher debug traces for operand creation and result liveness.
- Good tests include conditional predicates, nested method calls, `CondRefOf`, deferred field creation, implicit-return slack behavior, and namepath evaluation inside `Package`, `Buffer`, and `Region` constructors.
- The file has no meaningful local feature guards beyond standard ACPICA build options, but some behavior changes when interpreter slack is enabled globally.
