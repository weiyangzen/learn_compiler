# Research: sources/linux/drivers/acpi/acpica/acobject.h

## Purpose
`acobject.h` defines `union acpi_operand_object`, the core internal runtime object model for ACPICA. It describes the fixed-size, reference-counted objects that the interpreter, namespace, event layer, and region handlers pass around during AML execution.

## Important APIs/Data Structures
- Common header layout is defined by `ACPI_OBJECT_COMMON_HEADER`, including `descriptor_type`, `type`, `reference_count`, and flags such as `AOPOBJ_DATA_VALID`.
- Concrete object variants include integers, strings, buffers, packages, events, mutexes, regions, methods, devices, power resources, processors, thermal zones, and multiple field types.
- Special runtime forms include `struct acpi_object_reference`, `struct acpi_object_addr_handler`, `struct acpi_object_notify_handler`, and `struct acpi_object_extra`.
- `union acpi_descriptor` and descriptor-type constants provide the shared casting model between operand objects, namespace nodes, states, and parse objects.

## Control Flow
Objects created from AML or namespace state move through a reference-counted lifecycle: allocation, initialization, attachment to namespace nodes, execution-time mutation or access, and eventual release or cache reuse. Different object variants carry the state required for control methods, regions, handlers, and reference operands.

## Dependencies
The header depends on namespace-node, parse-object, and ACPICA base-type definitions. Its layout intentionally mirrors parts of `struct acpi_namespace_node`, which is a critical dependency for descriptor casting.

## Integration Points
This is one of the deepest integration points in ACPICA. Namespace code attaches these objects to nodes, interpreter code evaluates and mutates them, event code stores handlers in them, and region code uses them to represent operation regions and fields.

## Risks
The union layout is highly sensitive. Packing, common-field offsets, flag correctness, and reference-count handling all have subsystem-wide impact. Misusing one object variant as another or breaking descriptor alignment can corrupt the entire interpreter.

## Test/Build Signals
Build success across parser, namespace, interpreter, and event modules is a minimum signal because all of them depend on this layout. Runtime signals are broad and indirect: object leaks, bad casts, handler corruption, or broken field access often trace back to this model.
