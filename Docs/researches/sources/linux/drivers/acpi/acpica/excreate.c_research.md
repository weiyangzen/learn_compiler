# Research: sources/linux/drivers/acpi/acpica/excreate.c

## Purpose
`excreate.c` implements AML named-object creation helpers. It materializes aliases, events, mutexes, regions, processors, power resources, and methods, then attaches the resulting internal objects to namespace nodes.

## Important APIs and data structures
- `acpi_ex_create_alias()`
- `acpi_ex_create_event()`
- `acpi_ex_create_mutex()`
- `acpi_ex_create_region()`
- `acpi_ex_create_processor()`
- `acpi_ex_create_power_resource()`
- `acpi_ex_create_method()`
- Data structures: `struct acpi_namespace_node`, `union acpi_operand_object`, region secondary object metadata (`extra.aml_start`, `extra.aml_length`, `extra.scope_node`).

## Control flow
Alias creation is namespace-node based rather than operand-object based. `acpi_ex_create_alias()` reads both operands as nodes, collapses alias-to-alias chains by dereferencing existing alias objects, validates the target node, then marks the new node as either `ACPI_TYPE_LOCAL_METHOD_ALIAS` or `ACPI_TYPE_LOCAL_ALIAS` while pointing `alias_node->object` at the target node.

Event and mutex creation both allocate internal objects, create the underlying OS primitive (`acpi_os_create_semaphore()` or `acpi_os_create_mutex()`), initialize object fields, attach the object to the target namespace node, and then drop the creator’s local reference so normal reference counting owns lifetime.

Region creation is more stateful. `acpi_ex_create_region()` returns early if the node already has an attached object, tolerates unknown space IDs with a warning instead of failing table load, allocates an `ACPI_TYPE_REGION` object, stores AML address/length operand locations in the secondary object for later runtime evaluation, initializes region runtime fields to zero or NULL, clears setup-related flags, and attaches the region to the namespace node.

Processor and power-resource creation simply allocate the right object type, copy constructor operands into the object fields, attach to the namespace node, and dereference the local creator reference.

Method creation allocates an `ACPI_TYPE_METHOD`, records AML start/length and node, decodes method flags into argument count and serialization metadata, attaches the method object, and finally removes the extra reference held on the method-flags operand.

## Dependencies
- Namespace attachment/lookup from `acnamesp.h`.
- Interpreter walk-state operands and AML opcode metadata from `acinterp.h` and `amlcode.h`.
- OS synchronization primitives for events and mutexes.

## Integration points
- Region objects created here later bind to address-space handlers from `evxfregn.c` and serve I/O through `exfldio.c` or `exconfig.c`.
- Methods created here become executable namespace content for the AML interpreter.
- Mutex objects are later managed by `exmutex.c`.

## Risks
- Region creation intentionally accepts invalid space IDs to preserve table-load progress, deferring failure until runtime access.
- Alias creation rewrites alias chains to one level of indirection; any code assuming multi-hop alias preservation would be wrong.
- Method serialization metadata is only partially realized here; actual mutex creation for serialized methods happens later in parsing/execution flow.

## Test/build signals
- Good signals include successful object attachment to namespace nodes, correct retention of AML metadata for regions/methods, and cleanup through reference dropping when OS primitive creation or namespace attachment fails.
