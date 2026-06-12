# Research: sources/linux/scripts/dtc/libfdt/fdt_rw.c

## Purpose
`fdt_rw.c` implements libfdt's in-place read-write operations for complete flattened device trees. It can add/delete reserve entries, rename nodes, create/resize/delete properties, append property data, add/delete subnodes, expand/reorder a blob into a mutable layout, and pack it back down.

## Important APIs/Data Structures
- Probe/layout helpers: `fdt_rw_probe_()`, `fdt_blocks_misordered_()`, `fdt_data_size_()`.
- Splice helpers: `fdt_splice_()`, `fdt_splice_mem_rsv_()`, `fdt_splice_struct_()`, `fdt_splice_string_()`.
- Mutation APIs: `fdt_add_mem_rsv()`, `fdt_del_mem_rsv()`, `fdt_set_name()`, `fdt_setprop_*()`, `fdt_appendprop()`, `fdt_delprop()`, `fdt_add_subnode*()`, `fdt_del_node()`.
- Layout APIs: `fdt_open_into()` and `fdt_pack()`.

## Control Flow
Public mutators call `FDT_RW_PROBE()` to require a complete version-17-compatible tree with memory reserve, structure, and strings blocks in mutable order. Property changes either resize an existing property with `fdt_resize_property_()` or insert a new property before the first child with `fdt_add_property_()`. All size-changing operations use splice helpers that `memmove()` later data and update affected header offsets/sizes. `fdt_open_into()` validates an input tree, computes reserve/structure/string sizes, reorders blocks if needed, expands totalsize to the destination buffer, and normalizes the tree to version 17. `fdt_pack()` compacts blocks and shrinks totalsize to actual data size.

## Dependencies
- Includes libfdt public/internal headers.
- Uses read-only traversal, property lookup, string-table search, reserve counting, and node-end computation.
- Uses `fdt_wip.c`'s `fdt_node_end_offset_()` for subtree deletion.

## Integration Points
- Used by libfdt clients that patch DTBs after compilation or firmware handoff.
- Overlay application uses these APIs to set properties and create subnodes in the base tree.
- `fdt_create_empty_tree()` relies on `fdt_open_into()` to turn sequential output into a mutable tree.

## Risks
- Any insertion/deletion can invalidate saved structure offsets; callers must rediscover nodes/properties after mutation.
- Buffer capacity is fixed by `fdt_totalsize()`; insufficient free space returns `FDT_ERR_NOSPACE`.
- Failed property creation can leave a newly added string unless rollback is enabled and succeeds.
- Read-write operations reject older or misordered blobs until `fdt_open_into()` normalizes them.

## Test/Build Signals
- Build signal: functions declared in `libfdt.h` link against this translation unit.
- Functional signal: add/set/append/delete property tests preserve valid headers and expected property contents.
- Layout signal: `fdt_open_into()` accepts both already ordered and misordered valid blobs, and `fdt_pack()` reduces totalsize to used data.
- Regression signal: subtree deletion removes all nested nodes and preserves surrounding structure traversal.
