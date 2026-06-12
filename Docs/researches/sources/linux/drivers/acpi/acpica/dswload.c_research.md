# Research: sources/linux/drivers/acpi/acpica/dswload.c

## Purpose
`dswload.c` implements dispatcher load-pass-one callbacks and pass initialization. Its job is to configure parse walks for load or execute phases, enter named AML objects into the namespace as tables are parsed, create early region/method metadata, and maintain scope-stack correctness during the first namespace-building pass.

## Important APIs And Data Structures
- `acpi_ds_init_callbacks()` selects parse flags and callback pairs for pass 0/1/2/3.
- `acpi_ds_load1_begin_op()` is the descending callback for namespace load pass 1.
- `acpi_ds_load1_end_op()` is the ascending callback for the same pass.
- `struct acpi_walk_state` supplies opcode metadata, parser state, scope info, deferred-node state, method-node context, and flags such as `ACPI_PARSE_MODULE_LEVEL` and `ACPI_PARSE_DEFERRED_OP`.
- Namespace nodes, parser ops, and AML opcode metadata are the main state objects manipulated here.

## Control Flow
`acpi_ds_init_callbacks()` is the entry point that configures a walk state for parse-only, load-pass-one, load-pass-two, or execution traversals. It sets parse flags such as `ACPI_PARSE_LOAD_PASS1`, `ACPI_PARSE_DELETE_TREE`, `ACPI_PARSE_DISASSEMBLE`, and the correct descending/ascending callback pair.

`acpi_ds_load1_begin_op()` runs on descent and only cares about named AML opcodes. It extracts the target name from the AML stream, maps the AML opcode to an internal object type, and then either looks up or creates the corresponding namespace node. `Scope` is special: it must target an already existing scoping object, though the code tolerates some firmware defects by coercing invalid integer/string/buffer targets to `ACPI_TYPE_ANY`. For other named ops it calls `acpi_ns_lookup()` in `ACPI_IMODE_LOAD_PASS1` with carefully chosen flags that prevent upward search and optionally allow overrides or deferred-op reuse.

The function also avoids creating namespace entries while parsing control-method bodies during load pass one; those names are created later at execution time. When a node is found or created, it is attached to the parser op so later stages can recover it cheaply, and the op is appended into the parser tree.

`acpi_ds_load1_end_op()` runs on ascent. It handles a disassembler-specific early create-buffer-field case, initializes field objects for field-family opcodes outside methods, creates region objects for `OpRegion` and `DataRegion`, adjusts `Name` node types based on the initializer opcode, and creates method objects as soon as method declarations are seen so later pass-one parsing can recognize invocations and argument counts. For named objects that open scopes, it pops the scope stack when leaving the object.

## Dependencies
- ACPICA parser and AML opcode metadata layers.
- Namespace lookup/attachment services in `acnamesp.h`.
- Dispatcher helpers for field creation, method creation, and scope management.
- Optional ASL compiler/disassembler support through `acdisasm.h`.

## Integration Points
- `acpi_ds_init_aml_walk()` in `dswstate.c` installs these callbacks for pass one.
- Pass-one nodes created here are consumed by `dswload2.c` for second-pass object creation and by `dswexec.c` during runtime execution.
- Region objects created here are later initialized through event-manager region code.
- Method metadata created here enables parser recognition of control-method invocations during later parse passes.

## Risks
- Namespace insertion flags are policy-heavy; an incorrect override or upsearch rule can silently change name binding.
- Firmware-compatibility coercions for invalid `Scope` targets preserve bootability but risk masking real namespace corruption.
- Creating some objects during disassembly-only walks changes behavior specifically to help disassemblers resolve names, so changes here can easily break tooling without affecting runtime execution.
- Skipping object creation inside method bodies is essential; violating that rule would pollute the global namespace with method-local artifacts.

## Test/Build Signals
- Runtime diagnostics include namespace errors, scope-type warnings, and debug traces for object-type override and scope pushes/pops.
- Regression cases should include duplicate names, `External` retyping, malformed `Scope` targets, deferred opcodes, method declarations, and region creation during load.
- `ACPI_ASL_COMPILER` builds expose additional disassembly behavior and should be part of coverage for this file.
