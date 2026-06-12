# Research: sources/linux/drivers/acpi/acpica/exresolv.c

## Purpose
Implements the generic ACPICA resolver that turns interpreter stack entries into concrete values and, when needed, walks chains of reference objects to discover the underlying base object and exposed ACPI type.

## Important APIs/Data Structures
- `acpi_ex_resolve_to_value` is the public value resolver for stack entries.
- `acpi_ex_resolve_object_to_value` handles operand-object descriptors, especially reference classes and field objects.
- `acpi_ex_resolve_multiple` traverses nested references for `ObjectType`, `SizeOf`, and similar metadata queries.
- Reference classes handled explicitly include `LOCAL`, `ARG`, `INDEX`, `REFOF`, `NAME`, `TABLE`, and `DEBUG`.

## Control Flow
`acpi_ex_resolve_to_value` first validates the stack entry, then resolves operand descriptors through `acpi_ex_resolve_object_to_value` and namespace nodes through `acpi_ex_resolve_node_to_value`. `acpi_ex_resolve_object_to_value` branches on operand type: locals/args are fetched from method state, package indexes are optionally dereferenced depending on the active opcode, `NAME` references are replaced with the referenced node or attached object, deferred buffers/packages are materialized, and field objects are read immediately into value objects. `acpi_ex_resolve_multiple` is different: it preserves metadata instead of forcing full field evaluation where possible, walking through nested references until it reaches a base object or node type, detecting circular references, translating package-index references to referenced element types, and converting internal field/scope types to external ACPI-visible types before returning.

## Dependencies
Includes `accommon.h`, `amlcode.h`, `acdispat.h`, `acinterp.h`, and `acnamesp.h`. It depends on namespace resolution, dispatcher method-data accessors, deferred package/buffer construction, and field-read helpers.

## Integration Points
This module is central to AML execution: operand validation, stores, unary operators, and metadata operations all rely on it. It is the bridge between raw interpreter references and the concrete operands expected by math, logic, field, and namespace subsystems.

## Risks
Resolution behavior depends on opcode context, especially for package indexes and `CopyObject`, so using the wrong walk-state opcode would alter dereference semantics. `acpi_ex_resolve_multiple` is intentionally careful not to conflate base-object type discovery with immediate value fetch; simplifying it could break `ObjectType`/`SizeOf` behavior. Reference replacement also changes ownership mid-function, making refcount mistakes a primary risk.

## Test/Build Signals
The file emits targeted diagnostics for null operands, unknown reference classes, uninitialized package elements, circular references, and unresolved nodes. Strong coverage would include locals/args, package indexes under normal execution versus method-call/copy-object contexts, name references to device/thermal objects, field reads, and `ObjectType`/`SizeOf` over nested references.
