# Research: sources/linux/drivers/acpi/acpica/dswload2.c

## Purpose
`dswload2.c` implements dispatcher load-pass-two callbacks. This pass finishes named-object creation, resolves namespace references such as namepaths and method calls, creates field/region/mutex/event/processor/power-resource objects, and performs region initialization that may trigger `_REG` connectivity handling.

## Important APIs And Data Structures
- `acpi_ds_load2_begin_op()` is the descending callback for second-pass namespace walks.
- `acpi_ds_load2_end_op()` is the ascending callback that performs most object finalization.
- `struct acpi_walk_state` again carries scope state, method context, operands, opcode metadata, and parser info.
- Namespace nodes attached to parser ops in pass one are reused heavily.
- Object-creation helpers include `acpi_ds_create_field()`, `acpi_ds_create_index_field()`, `acpi_ds_create_bank_field()`, `acpi_ex_create_region()`, `acpi_ex_create_method()`, and `acpi_ev_initialize_region()`.

## Control Flow
`acpi_ds_load2_begin_op()` first handles the special case of control execution outside methods by deferring to `acpi_ds_exec_begin_op()`. Otherwise it filters to namespace-relevant opcodes, obtains the name either from an existing parse op or directly from AML, maps the opcode to an object type, and then performs one of several lookup strategies.

Field-family opcodes do not create namespace nodes on descent. `AML_INT_NAMEPATH_OP` and `Scope` perform execute-mode lookup of existing objects rather than creating new nodes. `Scope` reuses root-node special handling and tolerates some invalid target types similarly to pass one. Other named ops either reuse the op’s existing node, push scope for scoping objects, or create/lookup a namespace node in `ACPI_IMODE_LOAD_PASS2`.

`acpi_ds_load2_end_op()` performs the real second-pass construction. It requires an opcode with `AML_NSOBJECT`, pushes the node into operand slot zero, pops scope for scoping objects, and then dispatches by opcode type. Create-field ops create field descriptors whose buffer/index operands are evaluated later. Named-field ops may initialize field objects during method execution and then create the specific field variant. Named-simple ops create processors, power resources, mutexes, events, or aliases after creating the needed operands.

Named-complex ops cover region, data-region, `Name`, and `Method`. Region-like ops may create runtime region objects for method execution and then call `acpi_ev_initialize_region()` so the event subsystem can attach address-space handlers and `_REG` state. `Name` flows into `acpi_ds_create_node()`, while `Method` ensures the method object exists with correct metadata. Method-call ops resolve the callee name to a method node and store it on the parse op for execution-time dispatch.

## Dependencies
- Namespace lookup and scope management services from dispatcher and namespace layers.
- Field/object creation services in interpreter/dispatcher code.
- Event-manager region initialization from `evregion.c`.
- Optional `ACPI_EXEC_APP` hooks for namespace initialization-file overrides.

## Integration Points
- Installed as the pass-two callback pair by `acpi_ds_init_callbacks()`.
- Called by `dswexec.c` for runtime creation of method-local named objects and create-field operations.
- Relies on pass-one namespace skeletons from `dswload.c`.
- Feeds event/address-space handling by invoking `acpi_ev_initialize_region()` as new regions come online.

## Risks
- Pass-two does both load-time and execution-time work; mixing those modes incorrectly can create global objects when only temporary method objects should exist.
- Region initialization may run code indirectly through `_REG`; callers must respect the interpreter-lock expectations documented in the surrounding code.
- Method-call resolution intentionally looks up `ACPI_TYPE_ANY` first and validates type afterward; changes to that pattern would alter diagnostics and fallback behavior.
- Scope push/pop must match the node recovered from pass one; any mismatch corrupts later namespace lookups.

## Test/Build Signals
- Strong observable signals include namespace errors, create-field failures, and region-initialization exceptions emitted with opcode context.
- Good tests include `OpRegion` and `_REG` interaction, runtime field creation in methods, aliases, `Scope(\)` and malformed scope targets, and method-call resolution after `Load()`-style namespace updates.
- `ACPI_EXEC_APP` and disassembler-oriented environments add extra code paths that deserve dedicated coverage.
