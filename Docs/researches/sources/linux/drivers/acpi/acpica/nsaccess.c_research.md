# Research: sources/linux/drivers/acpi/acpica/nsaccess.c

**Purpose**
This file provides top-level namespace initialization and lookup. It seeds the root namespace with predefined objects and resolves or creates namespace nodes from AML-internal pathnames.

**Important APIs/Data Structures**
- `acpi_ns_root_initialize()`: creates root predefined nodes like `_GPE`, `_OS_`, `_GL_`, `_OSI`.
- `acpi_ns_lookup(...)`: central resolver for internal AML names.
- Uses `struct acpi_namespace_node`, `union acpi_generic_state` for scope, `struct acpi_walk_state`, and predefined-name tables.
- Globals include `acpi_gbl_root_node`, `acpi_gbl_pre_defined_names`, `acpi_gbl_fadt_gpe_device`, and namespace lookup counters.

**Control Flow**
Root initialization acquires `ACPI_MTX_NAMESPACE`, skips work if already initialized, installs each predefined name directly under the root, optionally applies `acpi_os_predefined_override`, creates initial operand objects for methods/integers/strings/mutexes, attaches them to nodes, and finally looks up `\_GPE`. `acpi_ns_lookup` validates the return slot, establishes a prefix scope, parses root and parent prefixes, decodes single/dual/multi-name AML encodings, and resolves each segment with `acpi_ns_search_and_enter`. It handles special rules for alias nodes, load-vs-execute creation policy, parent-search semantics, and optional scope-stack pushes for scope-opening types.

**Dependencies**
Depends on node allocation/install helpers, object attachment, mutex/semaphore OSL services, pathname externalization utilities, dispatcher scope-stack helpers, and AML path prefix constants.

**Integration Points**
This file is core namespace infrastructure used by parsing, method execution, object conversion, and sleep-type lookup. Its owner tracking also feeds namespace cleanup paths in `nsalloc.c` and `nsload.c`.

**Risks**
Lookup semantics are subtle: wrong handling of parent prefixes, aliases, or search rules can misresolve names globally. Root initialization also contains special cases for `_OSI` and `_GL_`, so regressions can break OSI negotiation or the global lock.

**Test/Build Signals**
The file’s heavy debug tracing and explicit mutex discipline indicate high concurrency sensitivity. Valuable tests include repeated root initialization, relative vs absolute paths, alias traversal, prefix-must-exist behavior, and scope-opening side effects.
