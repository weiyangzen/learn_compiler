# Research: sources/linux/scripts/dtc/libfdt/fdt_wip.c

## Purpose
`fdt_wip.c` provides "work in progress" in-place operations that alter property data without changing blob size, or replace properties/nodes with `FDT_NOP` tags instead of physically splicing them out.

## Important APIs/Data Structures
- `fdt_setprop_inplace_namelen_partial()` updates a byte range within an existing property.
- `fdt_setprop_inplace()` replaces an existing property only when the new length exactly matches.
- `fdt_nop_property()` overwrites a property record with NOP tags.
- `fdt_node_end_offset_()` computes the end offset of a node subtree.
- `fdt_nop_node()` overwrites a whole node subtree with NOP tags.

## Control Flow
In-place setters locate property data with read-only lookup, verify bounds or exact length, and copy new bytes into the existing payload. NOP helpers locate the target property or subtree and write big-endian `FDT_NOP` words across the existing record range. `fdt_node_end_offset_()` walks nodes with depth tracking until it exits the starting subtree.

## Dependencies
- Includes libfdt headers and internal helpers.
- Uses `fdt_getprop*()`, `fdt_get_property_w()`, `fdt_next_node()`, and `fdt_offset_ptr_w()`.
- `fdt_rw.c` uses `fdt_node_end_offset_()` for physical node deletion.

## Integration Points
- Useful where a caller wants to suppress data while preserving offsets and total blob layout.
- In-place setters back public typed helpers in `libfdt.h` such as `fdt_setprop_inplace_u32()`.
- NOP records are skipped by traversal logic in `fdt.c` and `fdt_ro.c`.

## Risks
- These functions do not grow or shrink the blob; callers needing length changes must use `fdt_rw.c`.
- NOP ranges are word-based, so target lengths must correspond to structure-record alignment.
- In-place partial updates can write unaligned phandle locations, so callers should use libfdt load/store helpers for multi-byte values.

## Test/Build Signals
- Build signal: internal `fdt_node_end_offset_()` is available to read-write deletion code.
- Functional signal: exact-length property replacement changes data while preserving all offsets.
- Traversal signal: nopped properties/nodes disappear from normal iteration without corrupting subsequent nodes.
