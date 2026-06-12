# Research: sources/linux/drivers/acpi/acpica/nsdump.c

**Purpose**
This file provides namespace debug-dump utilities: printing internal AML pathnames, dumping object summaries or raw attached-object details, and enumerating full namespace paths.

**Important APIs/Data Structures**
- `acpi_ns_print_pathname(...)`: prints compressed AML nameseg sequences.
- `acpi_ns_dump_one_object(...)`: core per-node formatter.
- `acpi_ns_dump_objects(...)`, `acpi_ns_dump_object_paths(...)`, `acpi_ns_dump_entry(...)`.
- `acpi_ns_dump_tables(...)` under `ACPI_ASL_COMPILER`.
- Uses `struct acpi_walk_info`, `struct acpi_namespace_node`, and attached `union acpi_operand_object` layouts.

**Control Flow**
Most functionality is gated behind `ACPI_DEBUG_OUTPUT` or debugger support. Dump routines lock the namespace for the full walk, then use `acpi_ns_walk_namespace` callbacks to format either summaries or detailed object graphs. `acpi_ns_dump_one_object` prints node identity, owner, temporary-node markers, and type-specific payloads for methods, packages, buffers, regions, and field objects. When value-level debug is enabled, it also dumps raw descriptor bytes and follows some secondary pointers for nested data.

**Dependencies**
Depends on namespace walk helpers, path normalization helpers, descriptor-type utilities, debug-level globals, and low-level buffer dump support from `acoutput.h`.

**Integration Points**
This module is diagnostic infrastructure for namespace, parser, and interpreter debugging. It reflects attached-object layouts defined elsewhere, so it is tightly coupled to node/object representation internals.

**Risks**
Because it chases internal pointers for display, stale or corrupted namespace/object state can make diagnostics misleading or dangerous. The file itself notes obsolete portions, which suggests maintenance drift risk.

**Test/Build Signals**
The heavy compile-time gating is a strong signal that this is debug-only code. Useful validation includes summary vs object-display output, namespace locking during walks, and path formatting across nested scopes and aliases.
