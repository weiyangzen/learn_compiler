# Research: sources/linux/drivers/acpi/acpica/exoparg2.c

## Purpose
Implements executor handlers for AML opcodes with two primary operands. The file covers notification dispatch, divide/mod arithmetic, concatenation and string conversion, index-reference creation, logical/binary comparisons, and synchronization primitives such as `Acquire` and `Wait`.

## Important APIs/Data Structures
- `acpi_ex_opcode_2A_0T_0R`, `acpi_ex_opcode_2A_2T_1R`, `acpi_ex_opcode_2A_1T_1R`, and `acpi_ex_opcode_2A_0T_1R` encode the operand/target/return contract.
- `struct acpi_walk_state` provides `operands`, `opcode`, `op_info->flags`, and `result_obj`.
- Core helpers are `acpi_ev_is_notify_object`, `acpi_ev_queue_notify_request`, `acpi_ut_divide`, `acpi_ex_do_math_op`, `acpi_ex_do_concatenate`, `acpi_ex_concat_template`, `acpi_ex_store`, `acpi_ex_do_logical_numeric_op`, and `acpi_ex_do_logical_op`.
- `ACPI_TYPE_LOCAL_REFERENCE` objects are created for `Index()` and populated with `reference.class`, `target_type`, `where`, `index_pointer`, and `object`.

## Control Flow
The zero-target form validates `Notify()` recipients and queues asynchronous notify requests instead of invoking handlers inline. The two-target form only serves `Divide`, producing quotient and remainder objects, storing both to target references, and returning the quotient via `result_obj`. The one-target/one-return form first fast-paths simple math via `AML_MATH`, then handles `Mod`, data concatenation, buffer-to-string conversion with null/length truncation, resource-template concatenation, and `Index`. `Index` validates bounds against strings, buffers, or packages, creates a reference object describing the selected element, stores that reference into the destination target, and also returns it. The no-target logical form creates an integer truth value and routes either through logical helpers or timeout-aware `Acquire`/`Wait` helpers that convert `AE_TIME` into AML boolean true.

## Dependencies
Includes `accommon.h`, `acparser.h`, `acinterp.h`, `acevents.h`, and `amlcode.h`. It depends on the event subsystem for notify handling and on executor/store helpers for result propagation and reference semantics.

## Integration Points
Works directly with dispatcher-provided resolved operands. Results are written back through `acpi_ex_store`, meaning downstream target semantics come from the store subsystem. `Notify` integrates with ACPICA event delivery, while `Acquire`/`Wait` integrate with interpreter blocking logic implemented in `exsystem.c`.

## Risks
`Index()` is a sharp edge because it constructs long-lived reference objects into package elements and byte-addressable strings/buffers; wrong reference ownership would corrupt later dereferences. The asynchronous `Notify` path can hide ordering assumptions because AML completion and handler execution are decoupled. `Divide`/`Mod` rely on shared division helpers for zero-divisor handling, so callers only see status propagation here.

## Test/Build Signals
The file emits BIOS exceptions for out-of-range `Index` operations and uses standard ACPICA tracing/error macros around every opcode family. Good coverage signals are AML for `Notify`, `Divide`, `Mod`, `Concat`, `ToString`, `Index` on all three container types, and timeout behavior for `Acquire` and `Wait`.
