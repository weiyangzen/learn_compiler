# Research: sources/linux/scripts/dtc/livetree.c

## Purpose
`livetree.c` manages dtc's mutable in-memory device tree. It builds, merges, searches, sorts, labels, phandles, reserve entries, and overlay metadata before serialization.

## Important APIs/Data Structures
- Tree builders: `build_property()`, `build_node()`, `build_reserve_entry()`, `build_dt_info()`.
- Mutators: `add_property()`, `delete_property()`, `add_child()`, `delete_node()`, `merge_nodes()`, `append_to_property()`.
- Lookup helpers: `get_property()`, `get_subnode()`, `get_node_by_path()`, `get_node_by_label()`, `get_node_by_phandle()`, `get_node_by_ref()`.
- Phandle helpers: `get_node_phandle()`, `fixup_phandles()`, `local_fixup_phandles()`.
- Overlay metadata generators: `generate_label_tree()`, `generate_fixups_tree()`, `generate_local_fixups_tree()`, `generate_labels_from_tree()`.
- Sorting: `sort_tree()` orders reserve entries, properties, and subnodes.

## Control Flow
Parser/front-end code builds nodes and properties in lists, then merges overlays or repeated node definitions with `merge_nodes()`. Lookup functions recursively walk the tree by path, label, or phandle. Phandle generation allocates unique integer handles and adds `phandle`/`linux,phandle` properties according to the configured format. Label/fixup generation walks markers embedded in property data, creating `__symbols__`, `__fixups__`, and `__local_fixups__` subtrees for plugin overlays. Sorting converts linked lists to arrays, `qsort()`s them, and rebuilds the lists.

## Dependencies
- Includes `dtc.h` and `srcpos.h`.
- Relies on tree/list macros, marker types, data-buffer helpers, phandle format globals, and diagnostic globals from dtc.
- Uses source-position copy/extend/free helpers to preserve diagnostics across merges.

## Integration Points
- Central representation shared by DTS parser, filesystem import, blob import, semantic checks, and output serializers.
- `flattree.c` serializes `struct dt_info` produced here.
- Overlay generation here produces metadata consumed by libfdt overlay application.
- Checks and parser code use lookup helpers to resolve references and validate tree content.

## Risks
- Many operations mutate linked-list ownership; callers must not reuse nodes/properties after merging or deletion.
- `get_node_phandle()` uses a static local counter, so repeated independent trees in one process can interact unless existing phandle search catches up.
- Fixup metadata encoding is string/offset sensitive; malformed existing `__fixups__` or `__local_fixups__` nodes trigger warnings and partial generation.
- Deleted nodes/properties remain in some list traversals via `_withdel` macros; code must choose the correct iterator.

## Test/Build Signals
- Build signal: dtc parser/checker/serializer objects link against these tree helpers.
- Functional signal: repeated node definitions merge as expected, delete directives mark content deleted, and references resolve by path, label, and phandle.
- Overlay signal: compiling plugin DTS emits correct `__symbols__`, `__fixups__`, and `__local_fixups__` metadata.
- Determinism signal: `sort_tree()` yields stable property, subnode, and reserve-map order.
