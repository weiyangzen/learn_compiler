# Research: sources/linux/drivers/acpi/acpica/nssearch.c

## Purpose
`nssearch.c` implements the core namespace name lookup primitives used during table load, namespace resolution, and method execution. It searches a single scope, optionally searches parent scopes according to ACPI scoping rules, and creates new namespace nodes when the interpreter is in a load pass that allows insertion.

## Important APIs/Data Structures
- `acpi_ns_search_one_scope()` linearly scans a parent node’s child list for a 4-character ACPI name.
- `acpi_ns_search_parent_tree()` performs upward lookup through enclosing scopes when the object type permits upsearch.
- `acpi_ns_search_and_enter()` is the main combined lookup-and-create entry point, parameterized by interpreter mode, object type, and namespace flags.
- The code works directly on `struct acpi_namespace_node` peer/child chains and uses `acpi_walk_state` for ownership and override context during insertion.

## Control Flow
- `acpi_ns_search_one_scope()` walks `parent_node->child` through peer links, resolves method aliases when it finds `ACPI_TYPE_LOCAL_METHOD_ALIAS`, and returns the matched node.
- `acpi_ns_search_parent_tree()` stops immediately at the root or for object types marked local by `acpi_ns_local()`. Otherwise it repeatedly calls `acpi_ns_search_one_scope()` on ancestor scopes.
- `acpi_ns_search_and_enter()` validates inputs, repairs non-printable names with `acpi_ut_repair_name()`, searches the current scope, optionally performs parent search outside load pass 1, and only creates a node when not in execute mode.
- When a matching node is found and `ACPI_NS_OVERRIDE_IF_FOUND` is set, it either reuses the node with a cleared attachment or removes it entirely, depending on runtime override policy.

## Dependencies
- Depends on namespace utilities from `acnamesp.h`, especially `acpi_ns_local()`, `acpi_ns_get_type()`, `acpi_ns_create_node()`, and `acpi_ns_install_node()`.
- Uses type/name formatting helpers from `accommon.h` for debug output.
- Under `ACPI_ASL_COMPILER`, it also marks unresolved/external objects with `ANOBJ_IS_EXTERNAL`.

## Integration Points
- This file sits on the hot path for namespace loading, method name resolution, and namepath parsing from AML.
- Parser and dispatcher code call into this logic whenever a named opcode needs to resolve or install a namespace object.
- Override-aware behavior is relevant to SSDT/table replacement flows where existing namespace entries may be intentionally superseded.

## Risks
- Scope search is purely linear over sibling lists. That matches ACPICA expectations, but lookup cost scales with namespace fan-out.
- The override path deletes children or clears attached objects in place; incorrect caller assumptions about ownership could create stale references.
- Name repair makes broken firmware tolerable, but it also means the final namespace may differ from raw AML input.
- The file’s semantics change based on interpreter mode and flags, so bugs often arise from incorrect call-site flag selection rather than the search loop itself.

## Test/Build Signals
- Dense `ACPI_DEBUG_PRINT` instrumentation around lookup success, failure, and override behavior provides strong runtime tracing when namespace debugging is enabled.
- The comments explicitly justify the linear-search implementation, signaling that behavior stability and simplicity are favored over optimization.
- No standalone tests live here; coverage comes through namespace-loading, disassembly, and control-method execution paths that rely on symbol lookup.
