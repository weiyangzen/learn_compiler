# Research: sources/linux/drivers/of/resolver.c

## Purpose
`resolver.c` relocates overlay-local phandles and resolves overlay references to labels in the live devicetree before an overlay is applied.

## Important APIs/data structures
The exported API is `of_resolve_phandles(struct device_node *overlay)`. Important helpers are `live_tree_max_phandle()`, `adjust_overlay_phandles()`, `adjust_local_phandle_references()`, `update_usages_of_a_phandle_reference()`, and `node_name_cmp()`.

The function operates on standard overlay metadata nodes: `__local_fixups__`, whose mirrored subtree lists offsets of local phandle references, and `__fixups__`, whose properties map live-tree symbol names to overlay property locations that need live phandle values.

## Control flow
`of_resolve_phandles()` validates that the overlay pointer is non-null and detached. It computes `phandle_delta` as one greater than the maximum phandle currently present in the live tree, then calls `adjust_overlay_phandles()` to add the delta to every valid local node phandle and its `phandle`/`linux,phandle` properties.

It then finds `__local_fixups__` and calls `adjust_local_phandle_references()` to walk the fixup subtree in parallel with the overlay subtree. Each listed offset in each matching property is bounds-checked and adjusted by the same delta.

If the overlay has no `__fixups__` node, resolution is complete. Otherwise the resolver finds the live `/__symbols__` node, looks up each fixup property name as a symbol, resolves the symbol path to a live node, reads that node's phandle, and calls `update_usages_of_a_phandle_reference()` to patch every `path:property:offset` tuple in the overlay.

## Dependencies
The file depends on OF node traversal, raw `devtree_lock` scanning of all nodes, OF property parsing, big-endian phandle storage, string parsing, and detached overlay trees produced by FDT unflattening. Overlay application is expected to serialize resolver and apply operations with `of_overlay_mutex_lock()`.

## Integration points
`overlay.c` calls `of_resolve_phandles()` before building an overlay changeset. `unittest.c` also calls it when attaching unittest data and overlay base data. The live `/__symbols__` node is produced by devicetree compilation with symbol generation and is also updated by overlay symbol handling in `overlay.c`.

## Risks
Incorrect serialization could allocate overlapping phandle ranges for concurrent overlays. Malformed fixup tuples, missing properties, out-of-bounds offsets, absent `/__symbols__`, or unresolved labels cause negative errors and prevent overlay application. The resolver mutates the detached overlay in place, so callers should not reuse a failed partially modified overlay as pristine input.

## Test/build signals
`unittest.c` covers successful resolution while adding testcase data and includes negative overlay cases such as `overlay_bad_unresolved`, `overlay_bad_phandle`, and `overlay_bad_symbol`. `unittest-data/Makefile` enables `-@` for relevant test overlays so `__symbols__` and fixup metadata exist. Runtime error logs beginning with `OF: resolver:` are the main diagnostic signal.
