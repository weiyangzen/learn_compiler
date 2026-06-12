# Research: sources/linux/drivers/acpi/acpica/nsobject.c

**Purpose**
This file manages operand objects and auxiliary data attached to namespace nodes, including reference counting, detachment, and handler-tagged side data.

**Important APIs/Data Structures**
- `acpi_ns_attach_object(...)`, `acpi_ns_detach_object(...)`.
- `acpi_ns_get_attached_object(...)`, `acpi_ns_get_secondary_object(...)`.
- `acpi_ns_attach_data(...)`, `acpi_ns_detach_data(...)`, `acpi_ns_get_attached_data(...)`.
- Uses `struct acpi_namespace_node`, `union acpi_operand_object`, and `ACPI_TYPE_LOCAL_DATA` sidecar objects.

**Control Flow**
Attachment validates the node, canonicalizes the source object (including the “source is a namespace node with attached object” case), detaches any existing primary object, increments references on the new object, appends existing side-data objects after the new descriptor chain, and updates node type/object pointers. Detach removes region address-range registrations, frees method AML buffers when the node owns them, unlinks primary/secondary descriptors from any trailing data objects, clears the node back to `ACPI_TYPE_ANY`, and drops the reference. Data attachment/detachment walks the linked object list and enforces one data attachment per handler.

**Dependencies**
Relies on reference-count helpers, address-range bookkeeping, node-name/type utilities, and descriptor-type conventions shared across ACPICA.

**Integration Points**
This file underpins most namespace value storage. `nsalloc.c` calls detachment during node deletion, `nseval.c` reads attached objects for execution/resolution, and attached-data APIs support higher-level subsystems that associate opaque state with namespace nodes.

**Risks**
Object-list manipulation is subtle because primary objects, secondary descriptors, and local-data descriptors share one linked chain. Reference-count or unlinking mistakes would cause leaks, double-frees, or detached data becoming unreachable.

**Test/Build Signals**
High-value tests include replacing attached objects while preserving data objects, detaching region objects, duplicate handler rejection in `acpi_ns_attach_data`, and secondary-object retrieval on multi-descriptor operand objects.
