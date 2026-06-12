# Research: sources/linux/drivers/acpi/acpica/nswalk.c

## Purpose
`nswalk.c` provides generic namespace tree traversal. It exposes low-level peer iteration helpers and a non-recursive depth-first walker that other ACPICA services reuse for enumeration, diagnostics, and device discovery.

## Important APIs/Data Structures
- `acpi_ns_get_next_node()` returns the first child of a parent or the next peer after a previously returned child.
- `acpi_ns_get_next_node_typed()` filters sibling iteration by `acpi_object_type`.
- `acpi_ns_walk_namespace()` is the main callback-driven traversal routine. It accepts descending and ascending callbacks, a maximum depth, and behavior flags such as `ACPI_NS_WALK_UNLOCK` and `ACPI_NS_WALK_TEMP_NODES`.
- The traversal works directly on `struct acpi_namespace_node` child/peer/parent links without building auxiliary stacks beyond a few local variables.

## Control Flow
- The walk normalizes `ACPI_ROOT_OBJECT` to `acpi_gbl_root_node`, starts at the first child of `start_node`, and tracks `parent_node`, `child_node`, `level`, and a `node_previously_visited` flag.
- For each visited node, it can skip temporary nodes, filter by type, optionally drop the namespace mutex before invoking callbacks, and propagate callback control statuses such as `AE_CTRL_DEPTH` or `AE_CTRL_TERMINATE`.
- Descent continues until the maximum depth is reached or the callback requests depth pruning. Then the walker re-visits nodes on ascent and proceeds through peers before climbing upward.
- The algorithm is iterative, so it avoids C recursion while still supporting both descending and ascending callback phases.

## Dependencies
- Depends on namespace node topology defined in `acnamesp.h`.
- Uses namespace mutex helpers from `accommon.h` when `ACPI_NS_WALK_UNLOCK` is active.
- Integrates with ACPICA’s status-code protocol for control exceptions.

## Integration Points
- Exported namespace enumeration APIs such as `acpi_walk_namespace()` and device discovery in `nsxfeval.c` build directly on this file.
- Debugger or dump code can opt into temporary-node traversal by setting `ACPI_NS_WALK_TEMP_NODES`.
- The unlocked-callback mode is designed for callbacks that need to call back into namespace services without deadlocking.

## Risks
- Unlocking around callbacks introduces a deliberate race window: temporary nodes can disappear unless callers exclude them or accept the risk.
- The walker assumes namespace child/peer links remain structurally valid across traversal. Corruption elsewhere will surface here as invalid iteration.
- Control-flow correctness depends on nuanced ACPICA status codes; mishandling `AE_CTRL_DEPTH` or `AE_CTRL_TERMINATE` at call sites can produce incomplete walks.

## Test/Build Signals
- The walker is heavily documented and instrumented with `ACPI_FUNCTION_TRACE`, reflecting that it is shared infrastructure rather than one-off logic.
- There are no built-in tests, but the API is exercised transitively by namespace enumeration, device matching, and debugger tree-walk features.
- The support for both descending and ascending callbacks is a clear architectural signal that this routine serves multiple subsystem consumers, not just one traversal pattern.
