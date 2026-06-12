# Research: sources/linux/drivers/acpi/acpica/exoparg1.c

## Purpose
Implements ACPICA executor entry points for AML opcodes that consume zero or one primary operand. The file is the dispatcher-side runtime for timer, sleep/stall/reset/signal/unload, unary arithmetic/logical transforms, reference operators, conversions, `Store`, and several legacy or compatibility behaviors.

## Important APIs/Data Structures
- `struct acpi_walk_state` carries `opcode`, resolved `operands[]`, `result_obj`, and `op_info`.
- `acpi_ex_opcode_0A_0T_1R`, `acpi_ex_opcode_1A_0T_0R`, `acpi_ex_opcode_1A_1T_1R`, and `acpi_ex_opcode_1A_0T_1R` partition opcode handling by argument/target/return shape.
- Object creation and lifetime are managed with `acpi_ut_create_integer_object`, `acpi_ut_create_internal_object`, `acpi_ut_add_reference`, and `acpi_ut_remove_reference`.
- Integration-heavy helpers include `acpi_ex_store`, `acpi_ex_load_op`, `acpi_ex_convert_to_string`, `acpi_ex_convert_to_buffer`, `acpi_ex_convert_to_integer`, `acpi_ex_get_object_reference`, `acpi_ex_resolve_multiple`, and `acpi_ex_read_data_from_field`.

## Control Flow
Each executor entry switches on `walk_state->opcode` after dispatcher operand resolution. `acpi_ex_opcode_0A_0T_1R` only handles `Timer()` and installs an integer result. `acpi_ex_opcode_1A_0T_0R` forwards synchronization and timing opcodes to system helpers. `acpi_ex_opcode_1A_1T_1R` handles unary value-producing operations, stores computed results into the target operand, and preserves special semantics for `Store`, `Load`, `ConditionalRefOf`, and conversion operators. `acpi_ex_opcode_1A_0T_1R` covers logical-not, increment/decrement with writeback through references, metadata queries like `ObjectType`/`SizeOf`, and dereference flows that branch on namespace nodes, AML reference classes, strings naming objects, buffer/package indexes, and field objects. All paths centralize cleanup through reference drops and `walk_state->result_obj` installation.

## Dependencies
Depends on executor, parser, dispatcher, namespace, and AML description headers: `accommon.h`, `acparser.h`, `acdispat.h`, `acinterp.h`, `amlcode.h`, and `acnamesp.h`. Runtime behavior depends heavily on other executor modules for stores, conversions, field reads, namespace lookup, table load/unload, and OS timer access.

## Integration Points
Called from the ACPICA dispatcher after operand resolution. It feeds results back into interpreter state via `walk_state->result_obj`, invokes namespace services for `DerefOf`/`RefOf` and `SizeOf`/`ObjectType`, and bridges to OS-facing helpers through `acpi_os_get_timer`, sleep/stall/event primitives, and table load/unload logic.

## Risks
This file mixes many AML corner cases, so reference-count discipline is the main maintenance risk. `DerefOf` contains several descriptor-type branches where returning a node versus an attached object changes later semantics. Numeric conversion paths (`FromBCD`, `ToBCD`, increment/decrement resolution) can surface overflow or type errors late. `Store` is intentionally special because the source object may become the implicit return object, so accidental refcount changes would create leaks or use-after-free behavior.

## Test/Build Signals
Build-time signals are the dense status-code usage (`AE_AML_*`, `AE_NO_MEMORY`, `AE_SUPPORT`) and pervasive debug/error tracing through `ACPI_ERROR`, `ACPI_EXCEPTION`, and `ACPI_FUNCTION_TRACE_STR`. There are no standalone tests in the file, so useful coverage signals would be AML exercising `Timer`, `Store`, `RefOf`/`DerefOf`, `ConditionalRefOf`, `SizeOf`, and conversion overflow cases under interpreter tracing.
