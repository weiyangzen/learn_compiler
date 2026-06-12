# Research: sources/linux/drivers/acpi/acpica/nsalloc.c

**Purpose**
This file manages namespace node lifecycle: allocation, installation into peer lists, removal, and subtree deletion by scope or owner.

**Important APIs/Data Structures**
- `acpi_ns_create_node(u32 name)` / `acpi_ns_delete_node(...)`.
- `acpi_ns_remove_node(...)`: unlink + delete one node.
- `acpi_ns_install_node(...)`: links a new child under a parent and propagates owner/method-modified-namespace metadata.
- `acpi_ns_delete_children(...)`, `acpi_ns_delete_namespace_subtree(...)`, `acpi_ns_delete_namespace_by_owner(...)`.
- Uses `struct acpi_namespace_node`, `struct acpi_walk_state`, and cached allocation globals.

**Control Flow**
Creation acquires nodes from `acpi_gbl_namespace_cache`, updates allocation tracking, and initializes descriptor type. Deletion first detaches the primary attached object, then walks any remaining `ACPI_TYPE_LOCAL_DATA` attachments and invokes their handlers before releasing the node back to the cache, except for the static root node. Subtree deletion acquires the namespace mutex, performs an explicit depth-first traversal using `acpi_ns_get_next_node`, detaches objects on descent, then bulk-deletes children while bubbling upward. Owner-based deletion performs a similar traversal but only removes nodes matching a target owner ID.

**Dependencies**
Relies on object attachment/detachment logic from `nsobject.c`, namespace iteration helpers, allocation caches from the OSL layer, and namespace mutex services.

**Integration Points**
This file is the cleanup backend for table-load rollback, table unload, and method-created temporary namespace objects. `acpi_ns_install_node` also tags methods that modify non-local namespace state.

**Risks**
Traversal correctness is critical; stale peer pointers or deletion ordering mistakes would corrupt the namespace. Owner-based cleanup is especially sensitive because it interleaves descent, detachment, and deferred node removal.

**Test/Build Signals**
The code includes explicit checks for unexpected grandchildren during child deletion and tracks allocation statistics, which are useful signals for leak/corruption tests. Key scenarios are node install/remove ordering, attached-data handler execution, and owner-scoped subtree teardown.
