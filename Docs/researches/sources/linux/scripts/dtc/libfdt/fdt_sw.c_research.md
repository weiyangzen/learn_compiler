# Research: sources/linux/scripts/dtc/libfdt/fdt_sw.c

## Purpose
`fdt_sw.c` implements libfdt's sequential-write API for constructing a flattened device tree from scratch in a caller-provided buffer.

## Important APIs/Data Structures
- Creation/lifecycle: `fdt_create_with_flags()`, `fdt_create()`, `fdt_resize()`, `fdt_finish()`.
- Reserve-map phase: `fdt_add_reservemap_entry()`, `fdt_finish_reservemap()`.
- Structure phase: `fdt_begin_node()`, `fdt_end_node()`, `fdt_property_placeholder()`, `fdt_property()`.
- Internal state uses `FDT_SW_MAGIC`, header offsets, `size_dt_struct`, `size_dt_strings`, and `last_comp_version` as temporary flags storage.
- `FDT_CREATE_FLAG_NO_NAME_DEDUP` controls string-table deduplication.

## Control Flow
`fdt_create_with_flags()` clears the buffer, writes sequential-write magic, initializes offsets, and leaves the blob in the reserve-map state. Reserve entries are appended in place until `fdt_finish_reservemap()` writes the terminating entry and moves to structure state. Node and property calls append tags and payloads to the structure block while property names are stored backwards from the end of the buffer. `fdt_finish()` appends `FDT_END`, moves the strings block after the structure block, adjusts property name offsets, updates totalsize, restores final magic and compatible-version fields, and leaves a complete read-only blob.

## Dependencies
- Includes libfdt public/internal headers.
- Uses low-level tag traversal from `fdt.c` during final string-offset correction.
- Uses string-table search helpers and endian conversion helpers.

## Integration Points
- Used by code that wants one-pass DTB construction without existing tree mutation.
- `fdt_create_empty_tree()` composes these APIs to build a minimal root-only tree.
- Public inline property helpers in `libfdt.h` call `fdt_property()`.

## Risks
- The API is stateful; calling reserve-map functions after structure output, or structure functions before finishing the reserve map, returns `FDT_ERR_BADSTATE`.
- The strings block grows backward while structure data grows forward, so space accounting must prevent overlap.
- `fdt_resize()` handles overlapping buffers carefully; incorrect future changes can clobber the tail string block.
- Name deduplication trades build time for compact output; disabling it can grow blobs.

## Test/Build Signals
- Build signal: sequential-write symbols declared in `libfdt.h` link correctly.
- Functional signal: create, reserve, root begin/end, property add, and finish produce a blob accepted by `fdt_check_header()` and read-only queries.
- State-machine signal: out-of-order API calls return `FDT_ERR_BADSTATE`.
- Capacity signal: small buffers return `FDT_ERR_NOSPACE` without producing a completed blob.
