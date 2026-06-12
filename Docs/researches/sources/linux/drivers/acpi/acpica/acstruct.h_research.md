# Research: sources/linux/drivers/acpi/acpica/acstruct.h

## Purpose
`acstruct.h` defines internal ACPICA working structures shared across parsing, namespace evaluation, and interpreter execution. Its main role is to give the parser/interpreter a compact representation of walk state, evaluation context, and debugger-facing execution metadata.

## Important APIs/Data Structures
- `struct acpi_walk_state` is the dominant structure. It carries parser state, interpreter operand/result stacks, current AML location, method locals/arguments, callbacks, control state, and bookkeeping such as owner ID and parse flags.
- `struct acpi_init_walk_info` records namespace/object initialization counters during table load or device/object initialization walks.
- `struct acpi_get_devices_info` packages a user callback, callback context, and optional HID filter for device enumeration.
- `union acpi_aml_operands` overlays operand arrays with AML-op-specific interpretations like `fatal`, `index`, and `mid`.
- `struct acpi_evaluate_info` bundles the inputs and outputs of namespace evaluation: prefix node, relative path, parameters, resolved node/object, predefined-name metadata, return-object metadata, and control flags.
- `struct acpi_device_walk_info`, `struct acpi_region_walk_info`, and `struct acpi_walk_info` are specialized counter/context structs for device walks and debugger displays.
- Macros like `ACPI_NEXT_OP_DOWNWARD`, `ACPI_NEXT_OP_UPWARD`, `ACPI_WALK_METHOD`, and the display-type constants define key state-machine flags.

## Control Flow
- `struct acpi_walk_state` is built to support bidirectional parse-tree walks. `next_op_info`, `prev_op`, `next_op`, and the downward/upward callback pointers allow coordinated descent and ascent through AML parse trees.
- Method execution reuses the same walk-state object, layering interpreter data such as operands, locals, results, scope stack, and current method metadata on top of parse state.
- `struct acpi_evaluate_info` reduces stack usage by moving namespace-evaluation state into one heap/stack object that can be passed through deeper call chains.
- Debugger display helpers rely on the walk-info structs and display-type flags to select summary versus object-level output.

## Dependencies
- References many ACPICA core types not defined here: `struct acpi_parse_state`, `struct acpi_namespace_node`, `union acpi_operand_object`, `union acpi_parse_object`, `union acpi_generic_state`, `struct acpi_thread_state`, and `struct acpi_opcode_info`.
- Assumes constants such as `ACPI_METHOD_NUM_ARGS`, `ACPI_METHOD_NUM_LOCALS`, and `ACPI_OBJ_NUM_OPERANDS` from other ACPICA headers.

## Integration Points
- Parser, dispatcher, and interpreter subsystems all share `struct acpi_walk_state`, making this header a cross-cutting execution contract.
- Namespace evaluation code consumes `struct acpi_evaluate_info` to pass resolved path/object and return-value expectations through evaluation.
- Debugger commands that inspect locals, arguments, results, current method, or call tree depend on the layout of `struct acpi_walk_state`.

## Risks
- `struct acpi_walk_state` is large and highly coupled. Changes can cascade into parser, interpreter, debugger, and namespace code simultaneously.
- Multiple concerns are co-located in one structure: parser progress, interpreter stacks, debugger state, and method metadata. That increases the chance of stale fields or unclear ownership.
- Array sizes for locals, args, and operands are compile-time fixed; any mismatch with interpreter assumptions becomes a memory-safety risk.

## Test/Build Signals
- The file is all declarations, so build signals come from successful compilation of parser/interpreter/debugger code that shares these structures.
- Comments explicitly identify dual use for leisurely tree walks and control-method execution, signaling that regression coverage needs both load-time walks and runtime execution paths.
- Debugger display structures (`acpi_region_walk_info`, `acpi_walk_info`) indicate that human inspection commands are one practical validation path for these layouts.
